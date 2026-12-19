#!/data/data/com.termux/files/usr/bin/bash

# ===== KEY SYSTEM =====
KEY="vua huy"

echo -n "Nhập key: "
read -r INPUT

if [ "$INPUT" != "$KEY" ]; then
  echo "Thằng ngu key sai rồi :)"
  exit 1
fi
echo "Key đúng rồi nhé"
# ======================

yes | pkg update -y
yes | pkg upgrade -y
pkg install -y curl wget grep unzip

cd ~ || exit 1

URLS=(
  "https://www.mediafire.com/file/dot9uq5ktd29x4x/Anya-Clone-Release.apk/file"
  "https://www.mediafire.com/file/ft3rve9e7t0gx6x/Roblox.Arceus.X.NEO.2.4.5.apk/file"
)

i=0
for U in "${URLS[@]}"; do
  i=$((i+1))
  N="app$i.apk"

  DL=$(curl -sL "$U" | grep -oP 'https://download[^"]+' | head -1)
  if [ -z "$DL" ]; then
    echo "Không lấy được link số $i"
    continue
  fi

  wget -q --show-progress -O "$N" "$DL" || { echo "Tải lỗi số $i"; continue; }

  if ! unzip -tq "$N" >/dev/null 2>&1; then
    echo "File số $i không phải APK hợp lệ, bỏ qua"
    rm -f "$N"
    continue
  fi

  su -c "cp '$PWD/$N' /data/local/tmp/$N \
    && chmod 644 /data/local/tmp/$N \
    && pm install -r /data/local/tmp/$N; \
    rm -f /data/local/tmp/$N"
done