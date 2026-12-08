# kubectl Aliases — gõ nhanh, đỡ mỏi tay

Bộ alias `kubectl` rút gọn cho công việc hằng ngày: xem pod/node/service, debug bằng `describe`/`events`, sửa nhanh manifest và xoá/thay tài nguyên khi bị "kẹt".

Mọi alias đều xoay quanh `k` = `kubectl`, nên chỉ cần nhớ một chữ cái là suy ra được các lệnh còn lại.

## Cài đặt

Thêm khối alias bên dưới vào cuối file cấu hình shell của bạn:

- Bash: `~/.bashrc`
- Zsh: `~/.zshrc`

Sau đó nạp lại:

```bash
source ~/.bashrc    # hoặc: source ~/.zshrc
```

Kiểm tra nhanh: `k version --client` hoặc `kgp`.

## Bộ alias

```bash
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
```

## Bảng tra nhanh

| Alias | Lệnh đầy đủ | Dùng khi nào |
|---|---|---|
| `k` | `kubectl` | Gõ tắt mọi lệnh kubectl |
| `kn <ns>` | `kubectl config set-context --current --namespace <ns>` | Đổi namespace mặc định cho context hiện tại |
| `gn` | `cat .kube/config \| grep namespace` | Xem nhanh namespace đang được set |
| `kg` | `kubectl get` | Liệt kê tài nguyên bất kỳ |
| `kgd` | `kubectl get deploy -o wide` | Xem deployment kèm thông tin mở rộng |
| `kgp` | `kubectl get pods -o wide` | Xem pod kèm IP và node |
| `kgpw` | `kubectl get pods -o wide --watch` | Theo dõi pod realtime |
| `kgpa` | `kubectl get pods -o wide -A` | Xem pod ở tất cả namespace |
| `kgn` | `kubectl get nodes -o wide` | Xem danh sách node |
| `kgs` | `kubectl get svc -o wide` | Xem service kèm ClusterIP, port |
| `kge` | `kubectl get events --sort-by=.metadata.creationTimestamp \| tail -8` | 8 event mới nhất để debug |
| `ked` | `kubectl edit deploy` | Sửa manifest deployment |
| `kep` | `kubectl edit pods` | Sửa manifest pod |
| `ken` | `kubectl edit nodes` | Sửa manifest node |
| `kes` | `kubectl edit svc` | Sửa manifest service |
| `ke` | `kubectl edit` | Sửa tài nguyên bất kỳ |
| `kc` | `kubectl create` | Tạo tài nguyên |
| `kcf <file>` | `kubectl create -f <file>` | Tạo từ YAML |
| `kd` | `kubectl describe` | Xem chi tiết tài nguyên bất kỳ |
| `kdd` | `kubectl describe deploy` | Xem chi tiết deployment |
| `kdp` | `kubectl describe pods` | Xem chi tiết pod |
| `kdn` | `kubectl describe nodes` | Xem chi tiết node |
| `kds` | `kubectl describe svc` | Xem chi tiết service |
| `kdel` | `kubectl delete` | Xoá tài nguyên |
| `kdelp` | `kubectl delete po --force --grace-period=0` | Xoá pod ngay (kiểu "restart" pod) |
| `krf <file>` | `kubectl replace --force -f <file>` | Xoá rồi tạo lại từ YAML |
| `krpf <file>` | `kubectl replace --force --grace-period=0 -f <file>` | Replace khi tài nguyên bị kẹt |
| `krp <ten> <image>` | `kubectl run <ten> --image=<image> --dry-run=client -o yaml` | Sinh YAML pod mẫu |
| `kcd <ten> <image>` | `kubectl create deploy <ten> --image=<image> --dry-run=client -o yaml` | Sinh YAML deployment mẫu |

## Lưu ý khi dùng

| Chỗ cần lưu ý | Giải thích |
|---|---|
| `kn` | Alias này **cần truyền tên namespace phía sau**, ví dụ `kn kube-system`, chứ chạy một mình sẽ báo thiếu tham số. |
| `gn` | Chỉ đúng khi bạn đứng trong thư mục có `.kube/config`. Nếu không, nên đổi thành `kubectl config view --minify \| grep namespace:`. |
| `kge` | Bản gốc bị lồng nháy sai (`--sort-by='.metadata...'` nằm trong nháy đơn khác) nên shell sẽ không chạy. Dùng bản đã sửa ở trên. |
| `nks`, `do`, `now`, `rb`, `crb` | Đây là **biến**, không phải alias — phải gọi bằng `$nks`, `$do`… Nhiều người mới copy về tưởng là alias nên gõ `nks` trực tiếp và bị "command not found". |
| `kdelp`, `krpf` | Dùng `$now` nên **xoá/thay ngay, không chờ graceful shutdown** — cẩn thận khi chạy trên môi trường thật, chỉ nên dùng ở dev/test. |
| `krp`, `kcd` | Chỉ **in YAML ra màn hình** (nhờ `$do = --dry-run=client -o yaml`), chưa tạo gì trên cluster. Muốn apply thật thì thêm `\| kubectl apply -f -` hoặc bỏ `$do`. |
| `kep`, `ken` | `edit` trên pod/node ít có tác dụng lâu dài (pod có thể bị thay thế, node do cloud/OS quản lý) — chỉnh xong có thể mất. |
