# PPU 服务器备份与恢复指令

## 1. 源服务器：备份前检查

``` bash
echo "========== DISK =========="
df -h / /nix 2>/dev/null || df -h /

echo "========== ROOT SIZE =========="
du -xhd1 /root 2>/dev/null | sort -h

echo "========== MOUNTS =========="
findmnt -rn -o TARGET,SOURCE,FSTYPE

echo "========== RUNNING TASKS =========="
ps -eo pid,ppid,stat,etime,args | grep -E '[p]ython|[t]orchrun|[a]ccelerate' || true
```

## 2. 源服务器：创建全量备份脚本

``` bash
cat > /root/backup_server_full.sh <<'BASH'
#!/usr/bin/env bash
set -Eeuo pipefail

TS=$(date +%Y%m%d_%H%M%S)
B="/root/SERVER_FULL_BACKUP_${TS}"

mkdir -p "$B/manifest"
chmod 700 "$B" "$B/manifest"
exec > >(tee -a "$B/backup.log") 2>&1
trap 'echo "[ERROR] Backup failed. Check $B/backup.log"' ERR

echo "BACKUP_DIR=$B"
echo "START=$(date)"

# System information
date > "$B/manifest/backup_date.txt"
uname -a > "$B/manifest/kernel.txt"
cat /etc/os-release > "$B/manifest/os_release.txt"
df -hT > "$B/manifest/disk_info.txt"
findmnt -rn -o TARGET,SOURCE,FSTYPE > "$B/manifest/mounts.txt"

dpkg-query -W -f='${binary:Package}\t${Version}\n' \
  > "$B/manifest/system_packages.txt" 2>&1 || true
ldconfig -p > "$B/manifest/shared_libraries.txt" 2>&1 || true

find /root -type l -printf '%p -> %l\n' > "$B/manifest/root_symlinks.txt"
find /usr/local -type l -printf '%p -> %l\n' > "$B/manifest/usr_local_symlinks.txt"

{
  for v in PATH LD_LIBRARY_PATH PYTHONPATH CUDA_HOME HF_HUB_OFFLINE TRANSFORMERS_OFFLINE TOKENIZERS_PARALLELISM; do
    if printenv "$v" >/dev/null 2>&1; then
      printf '%s=%s\n' "$v" "$(printenv "$v")"
    fi
  done
} > "$B/manifest/environment_variables.txt"

# Python package manifests
for py in \
  /usr/local/bin/python3.12 \
  /root/venvs/*/bin/python \
  /root/llm/.venv/bin/python \
  /root/llm/.venv-cpu-backup/bin/python
do
  if [ -x "$py" ]; then
    name=$(printf '%s' "$py" | sed 's#/#_#g')
    "$py" -m pip freeze --all > "$B/manifest/${name}.pip-freeze.txt" 2>&1 || true
  fi
done

# PPU information
(
  set +u
  for f in \
    /usr/local/PPU_SDK/CUDA_SDK/envsetup.sh \
    /usr/local/PPU_SDK/asight/envsetup.sh \
    /usr/local/PPU_SDK/ppu-smi/envsetup.sh
  do
    [ -f "$f" ] && source "$f" || true
  done
  command -v ppu-smi || true
  ppu-smi || true
) > "$B/manifest/ppu_device.txt" 2>&1

# Entire /root, excluding old and current backup directories
tar --numeric-owner --acls --xattrs --sparse --one-file-system \
  --exclude='./AGIQA_BACKUP_FULL_*' \
  --exclude='./SERVER_FULL_BACKUP_*' \
  -I 'gzip -1' \
  -cpf "$B/ROOT_ALL_DATA_${TS}.tar.gz" \
  -C /root .

# System/runtime directories
SYSTEM_ITEMS=()
for p in usr etc opt var home workspace srv mnt media boot tmp rtccache Dockerfile bin lib lib64 sbin; do
  if [ -e "/$p" ] || [ -L "/$p" ]; then
    SYSTEM_ITEMS+=("$p")
  fi
done

tar --numeric-owner --acls --xattrs --sparse --one-file-system \
  -I 'gzip -1' \
  -cpf "$B/SYSTEM_RUNTIME_${TS}.tar.gz" \
  -C / "${SYSTEM_ITEMS[@]}"

# Separate Nix filesystem
if [ -d /nix ]; then
  tar --numeric-owner --acls --xattrs --sparse --one-file-system \
    -I 'gzip -1' \
    -cpf "$B/NIX_STORE_${TS}.tar.gz" \
    -C /nix .
fi

# Archive integrity
for f in "$B"/*.tar.gz; do
  echo "Checking $(basename "$f")"
  gzip -t "$f"
  tar -tzf "$f" > /dev/null
  echo "[OK] $(basename "$f")"
done

echo "BACKUP COMPLETED: $(date)" > "$B/BACKUP_COMPLETE.txt"

# SHA256
(
  cd "$B"
  find . -type f ! -name SHA256SUMS.txt ! -name backup.log \
    -print0 | sort -z | xargs -0 -r sha256sum > SHA256SUMS.txt
  sha256sum -c SHA256SUMS.txt
)

echo "SERVER BACKUP COMPLETED SUCCESSFULLY"
echo "BACKUP_DIR=$B"
ls -lh "$B"
du -sh "$B"
df -h /
BASH

chmod 700 /root/backup_server_full.sh
```

## 3. 源服务器：启动备份并查看进度

``` bash
# 确认没有正在写入 checkpoint、日志或数据的任务后执行
nohup bash /root/backup_server_full.sh \
  > /root/AGIQA_NEW_BACKUP_RUN.log 2>&1 < /dev/null &

echo "BACKUP PID: $!"
```

``` bash
B=$(ls -td /root/SERVER_FULL_BACKUP_* | head -1)
echo "BACKUP DIRECTORY: $B"
tail -f "$B/backup.log"
```

``` bash
# 按 Ctrl+C 只退出日志查看，不会停止后台备份
```

## 4. 源服务器：备份完成后校验

``` bash
B=$(ls -td /root/SERVER_FULL_BACKUP_* | head -1)

cd "$B"
sha256sum -c SHA256SUMS.txt

ls -lh "$B"
du -sh "$B"
```

## 5. MobaXterm Local terminal：下载到移动硬盘

``` bash
SOURCE_IP="源服务器IP"
PORT=8888
KEY="/drives/c/Users/Windows用户名/.ssh/id_rsa"

BACKUP_NAME="SERVER_FULL_BACKUP_YYYYMMDD_HHMMSS"
REMOTE="root@${SOURCE_IP}:/root/${BACKUP_NAME}/"
DEST="/drives/g/ppu备份/${BACKUP_NAME}"

mkdir -p "$DEST"

rsync -rltvh \
  --progress --partial --append --timeout=3600 --stats \
  -e "ssh -x -T -i $KEY -p $PORT -o Compression=no -o ServerAliveInterval=30 -o ServerAliveCountMax=120 -o TCPKeepAlive=yes" \
  "$REMOTE" "$DEST/"
```

## 6. MobaXterm Local terminal：校验移动硬盘备份

``` bash
DEST="/drives/g/ppu备份/SERVER_FULL_BACKUP_YYYYMMDD_HHMMSS"

cd "$DEST"
sha256sum -c SHA256SUMS.txt
```

## 7. MobaXterm Local terminal：上传到新服务器

``` bash
NEW_IP="新服务器IP"
PORT=8888
KEY="/drives/c/Users/Windows用户名/.ssh/id_rsa"

BACKUP_NAME="SERVER_FULL_BACKUP_YYYYMMDD_HHMMSS"
SRC="/drives/g/ppu备份/${BACKUP_NAME}"
REMOTE="/root/${BACKUP_NAME}"

ssh -x -T -i "$KEY" -p "$PORT" "root@$NEW_IP" \
  "hostname; df -h /root; command -v rsync; mkdir -p '$REMOTE'; chmod 700 '$REMOTE'"

rsync -rltvh \
  --progress --partial --append --timeout=3600 --stats \
  -e "ssh -x -T -i $KEY -p $PORT -o Compression=no -o ServerAliveInterval=30 -o ServerAliveCountMax=120 -o TCPKeepAlive=yes" \
  "$SRC/" "root@$NEW_IP:$REMOTE/"
```

## 8. 新服务器：校验上传文件

``` bash
NEW_IP="新服务器IP"
PORT=8888
KEY="/drives/c/Users/Windows用户名/.ssh/id_rsa"
BACKUP_NAME="SERVER_FULL_BACKUP_YYYYMMDD_HHMMSS"

ssh -x -T -i "$KEY" -p "$PORT" "root@$NEW_IP" \
  "cd /root/$BACKUP_NAME && sha256sum -c SHA256SUMS.txt"
```

## 9. 新服务器：恢复前检查

``` bash
B=/root/SERVER_FULL_BACKUP_YYYYMMDD_HHMMSS

cd "$B"
sha256sum -c SHA256SUMS.txt

df -h /root /nix 2>/dev/null || df -h /root
ls -ld /usr/local/PPU_SDK /usr/local/cuda 2>/dev/null || true
python3 --version
findmnt -rn -o TARGET,SOURCE,FSTYPE
```

## 10. 新服务器：恢复 `/root` 用户数据

``` bash
B=/root/SERVER_FULL_BACKUP_YYYYMMDD_HHMMSS

# 仅在确认目标目录中没有需要保留的同名文件后执行。
# 保留新服务器自己的 .ssh 和备份目录。
tar --numeric-owner --acls --xattrs \
  --exclude='./.ssh' \
  --exclude='./SERVER_FULL_BACKUP_*' \
  --exclude='./AGIQA_BACKUP_FULL_*' \
  -xzpf "$B/ROOT_ALL_DATA_YYYYMMDD_HHMMSS.tar.gz" \
  -C /root
```

## 11. 新服务器：检查恢复后的项目

``` bash
du -sh /root/AGIQA /root/llm /root/venvs 2>/dev/null

ls -lah /root/AGIQA
ls -lah /root/AGIQA/outputs

du -sh /root/AGIQA/models/*

ls -ld /root/dataset /root/ImageReward /root/bert-base-uncased \
  /root/CQUPT5FoldCV /root/semantic_parsing_agiqa3k_v31

cat /root/venvs/agiqa_ppu/pyvenv.cfg
```

## 12. 新服务器：系统运行环境解压到暂存目录

``` bash
B=/root/SERVER_FULL_BACKUP_YYYYMMDD_HHMMSS

mkdir -p /root/restore_staging/system_runtime

tar -xzpf "$B/SYSTEM_RUNTIME_YYYYMMDD_HHMMSS.tar.gz" \
  -C /root/restore_staging/system_runtime

ls -lah /root/restore_staging/system_runtime/usr/local
ls -lah /root/restore_staging/system_runtime/etc
```

## 13. 新服务器：Nix 数据解压到暂存目录

``` bash
B=/root/SERVER_FULL_BACKUP_YYYYMMDD_HHMMSS

mkdir -p /root/restore_staging/nix

tar -xzpf "$B/NIX_STORE_YYYYMMDD_HHMMSS.tar.gz" \
  -C /root/restore_staging/nix

du -sh /root/restore_staging/nix
```

## 14. 新服务器：PPU 和 PyTorch 验证

``` bash
set +u

source /usr/local/PPU_SDK/CUDA_SDK/envsetup.sh
source /usr/local/PPU_SDK/asight/envsetup.sh
source /usr/local/PPU_SDK/ppu-smi/envsetup.sh

source /root/venvs/agiqa_ppu/bin/activate

ppu-smi
```

``` bash
python - <<'PY'
import sys
import torch

print("Python:", sys.version)
print("Torch:", torch.__version__)
print("CUDA available:", torch.cuda.is_available())
print("GPU count:", torch.cuda.device_count())

assert torch.cuda.is_available(), "PPU unavailable"

print("Device:", torch.cuda.get_device_name(0))

a = torch.randn(512, 512, device="cuda")
b = a @ a
torch.cuda.synchronize()

print("Matrix result:", b.shape)
print("PPU TEST PASSED")
PY
```

## 15. 新服务器：AGIQA 依赖导入验证

``` bash
source /root/venvs/agiqa_ppu/bin/activate

python - <<'PY'
import torch
import transformers
import timm
import ImageReward
import clip
import numpy
import pandas

print("Torch:", torch.__version__)
print("Transformers:", transformers.__version__)
print("timm:", timm.__version__)
print("NumPy:", numpy.__version__)
print("Pandas:", pandas.__version__)
print("ImageReward:", ImageReward.__file__)
print("CLIP:", clip.__file__)

print("AGIQA DEPENDENCY IMPORT TEST PASSED")
PY
```

## 16. 删除旧备份（新备份已下载并校验通过后）

``` bash
OLD="/root/旧备份目录的完整名称"

if [ -d "$OLD" ] && [ -f "$OLD/SHA256SUMS.txt" ]; then
  read -r -p "确认移动硬盘上的新备份已通过 SHA256。输入 YES 删除旧备份: " answer

  if [ "$answer" = "YES" ]; then
    rm -rf -- "$OLD"
    echo "OLD BACKUP REMOVED"
  else
    echo "CANCELLED"
  fi
fi
```
