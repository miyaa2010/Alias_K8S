Bộ Alias cho k8s

# ============================================================
# kubectl aliases — gõ nhanh, ngắn hơn
# Quy ước: mọi alias đều dựa trên "k" = kubectl
# Cách dùng: thêm khối này vào ~/.bashrc hoặc ~/.zshrc rồi `source ~/.bashrc`
# ============================================================

# ---------- 1. Lệnh gốc ----------
alias k='kubectl'                                    # gõ tắt kubectl -> k (mọi alias bên dưới đều dùng cái này)

# ---------- 2. Namespace / context ----------
alias kn='kubectl config set-context --current --namespace'   # đổi namespace mặc định của context hiện tại. Dùng: kn <ten-namespace>
alias gn='cat .kube/config | grep namespace'                  # xem nhanh namespace đang set trong file kubeconfig

# ---------- 3. Liệt kê tài nguyên (get) ----------
alias kg='k get'                                     # get chung: kg pods / kg svc / kg all ...
alias kgd='k get deploy -o wide'                     # xem deployment (kèm IP/node, replicas)
alias kgp='k get pods -o wide'                       # xem pod (kèm IP, node đang chạy)
alias kgpw='k get pods -o wide --watch'              # như kgp nhưng tự refresh liên tục, theo dõi pod realtime (Ctrl+C để thoát)
alias kgpa='k get pods -o wide -A'                   # xem pod ở TẤT CẢ namespace (-A = --all-namespaces)
alias kgn='k get nodes -o wide'                      # xem danh sách node (kèm IP, OS, runtime)
alias kgs='k get svc -o wide'                        # xem service (kèm ClusterIP, port, selector)
alias kge='k get events --sort-by=.metadata.creationTimestamp | tail -8'   # 8 event mới nhất, dùng để debug khi pod lỗi/không lên

# ---------- 4. Sửa (edit) tài nguyên ----------
alias ked='k edit deploy'                            # sửa trực tiếp manifest của deployment. Dùng: ked <ten-deploy>
alias kep='k edit pods'                              # sửa trực tiếp manifest của pod (ít dùng, pod thường do deploy quản lý)
alias ken='k edit nodes'                             # sửa manifest của node (VD: thêm label, taint)
alias kes='k edit svc'                               # sửa trực tiếp manifest của service
alias ke='k edit'                                    # edit chung: ke deploy/<ten>, ke cm/<ten> ...

# ---------- 5. Tạo (create) ----------
alias kc='k create'                                  # create chung: kc ns <ten>, kc cm <ten> ...
alias kcf='k create -f'                              # tạo tài nguyên từ file YAML. Dùng: kcf <file.yaml>

# ---------- 6. Mô tả / debug (describe) ----------
alias kd='k describe'                                # describe chung: kd pod <ten> ...
alias kdd='k describe deploy'                        # xem chi tiết deployment (trạng thái rollout, event, điều kiện)
alias kdp='k describe pods'                          # xem chi tiết pod (image, mount, event, lý do restart/CrashLoop...)
alias kdn='k describe nodes'                         # xem chi tiết node (capacity, allocatable, taint, pressure)
alias kds='k describe svc'                           # xem chi tiết service (selector, endpoints, port mapping)

# ---------- 7. Xoá / thay thế ----------
alias kdel='k delete'                                # xoá chung: kdel pod <ten>, kdel -f <file.yaml>
alias kdelp='k $now delete po'                       # xoá pod NGAY, không chờ graceful shutdown ($now = --force --grace-period=0), hay dùng để "restart" pod
alias krf='k replace --force -f'                     # xoá và tạo lại tài nguyên từ file YAML (force replace). Dùng: krf <file.yaml>
alias krpf='k replace $now -f'                       # như krf nhưng force + grace-period=0, dùng khi tài nguyên bị "kẹt" xoá mãi không xong

# ---------- 8. Hàm tạo nhanh tài nguyên (không phải alias, là function) ----------
krp() { kubectl run $1 --image=$2 $do; }             # tạo 1 pod tạm từ image, chỉ in YAML ra màn hình chứ chưa apply. Dùng: krp <ten> <image>
kcd() { kubectl create deploy $1 --image=$2 $do; }   # sinh YAML mẫu cho deployment (chưa apply). Dùng: kcd <ten> <image>

# ---------- 9. Biến môi trường dùng lại (export, KHÔNG phải alias) ----------
export nks='-n kube-system'                          # cờ namespace kube-system, dùng kèm lệnh khác. VD: kgp $nks
export do=' --dry-run=client -o yaml'                # chế độ chỉ sinh YAML, không tạo thật (dùng trong krp/kcd ở trên)
export now=' --force --grace-period=0'               # cờ xoá/thay ngay lập tức, bỏ qua thời gian chờ (dùng trong kdelp/krpf)
export rb='rolebinding'                              # gõ tắt resource rolebinding. VD: kd $rb <ten>
export crb='clusterrolebinding'                      # gõ tắt resource clusterrolebinding. VD: kd $crb <ten>
