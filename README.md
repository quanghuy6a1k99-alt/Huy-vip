#!/data/data/com.termux/files/usr/bin/bash

# ===== MÀU SẮC =====
R='\033[1;31m'; G='\033[1;32m'; Y='\033[1;33m'
B='\033[1;34m'; C='\033[1;36m'; W='\033[1;37m'; N='\033[0m'

# ===== HÀM UI =====
banner() {
  clear
  echo -e "${C}╔══════════════════════════════════════╗"
  echo -e "║${W}         HUY VIP - INSTALLER          ${C}║"
  echo -e "╚══════════════════════════════════════╝${N}"
  echo
}

ok()   { echo -e "${G}[✔]${N} $1"; }
err()  { echo -e "${R}[✘]${N} $1"; }
info() { echo -e "${B}[i]${N} $1"; }
warn() { echo -e "${Y}[!]${N} $1"; }

spinner() {
  local pid=$1 msg=$2 s='|/-\'
  while kill -0 "$pid" 2>/dev/null; do
    for ((k=0; k<4; k++)); do
      printf "\r${Y}[%s]${N} %s" "${s:k:1}" "$msg"
      sleep 0.1
    done
  done
  printf "\r\033[K"
}

run_step() {  # run_step "mô tả" lệnh...
  local msg=$1; shift
  ( "$@" >/dev/null 2>&1 ) &
  spinner $! "$msg"
  wait $! && ok "$msg" || warn "$msg (có cảnh báo)"
}

# ===== KEY SYSTEM (CHẠY ĐẦU TIÊN) =====
KEY="vua huy"

banner
echo -e "${W}         ◆ HỆ THỐNG XÁC THỰC KEY ◆${N}"
echo -e "${C}────────────────────────────────────────${N}"
echo -ne "${Y}🔑 Nhập key: ${N}"
read -r INPUT
echo

if [ "$INPUT" != "$KEY" ]; then
  echo -e "${R}╔══════════════════════════════════════╗"
  echo -e "║   ✘  KEY SAI - TRUY CẬP BỊ TỪ CHỐI   ║"
  echo -e "╚══════════════════════════════════════╝${N}"
  exit 1          # dừng toàn bộ, không chạy gì thêm
fi

echo -e "${G}╔══════════════════════════════════════╗"
echo -e "║    ✔  KEY ĐÚNG - ĐANG KHỞI ĐỘNG...   ║"
echo -e "╚══════════════════════════════════════╝${N}"
sleep 1.5

# ===== PHẦN CHẠY SAU KHI KEY ĐÚNG =====
banner
info "Đang cập nhật hệ thống..."
run_step "Update package"  bash -c 'yes | pkg update -y'
run_step "Upgrade package" bash -c 'yes | pkg upgrade -y'
run_step "Cài curl wget grep unzip" pkg install -y curl wget grep unzip

cd ~ || { err "Không vào được thư mục home"; exit 1; }

URLS=(
  "https://www.mediafire.com/file/dot9uq5ktd29x4x/Anya-Clone-Release.apk/file"
  "https://www.mediafire.com/file/ft3rve9e7t0gx6x/Roblox.Arceus.X.NEO.2.4.5.apk/file"
)
TOTAL=${#URLS[@]}

echo
echo -e "${C}──────── BẮT ĐẦU TẢI & CÀI APK ────────${N}"

i=0
for U in "${URLS[@]}"; do
  i=$((i+1))
  N_FILE="app$i.apk"
  echo
  echo -e "${W}▶ [$i/$TOTAL] Xử lý file $N_FILE${N}"

  DL=$(curl -sL "$U" | grep -oP 'https://download[^"]+' | head -1)
  if [ -z "$DL" ]; then
    err "Không lấy được link số $i"
    continue
  fi
  ok "Đã lấy link tải"

  info "Đang tải..."
  wget -q --show-progress -O "$N_FILE" "$DL" || { err "Tải lỗi số $i"; continue; }
  ok "Tải xong"

  if ! unzip -tq "$N_FILE" >/dev/null 2>&1; then
    err "File số $i không phải APK hợp lệ, bỏ qua"
    rm -f "$N_FILE"
    continue
  fi
  ok "APK hợp lệ"

  info "Đang cài đặt (root)..."
  if su -c "cp '$PWD/$N_FILE' /data/local/tmp/$N_FILE \
      && chmod 644 /data/local/tmp/$N_FILE \
      && pm install -r /data/local/tmp/$N_FILE; \
      rm -f /data/local/tmp/$N_FILE"; then
    ok "Cài đặt xong $N_FILE"
  else
    err "Cài đặt thất bại $N_FILE"
  fi
done

echo
echo -e "${G}╔══════════════════════════════════════╗"
echo -e "║          ✔  HOÀN TẤT TẤT CẢ         ║"
echo -e "╚══════════════════════════════════════╝${N}"