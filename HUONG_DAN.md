# Săn máy Oracle Free bằng GitHub Actions - không cần điện thoại bật

## Vì sao cách này ngon hơn Termux?
- Không tốn pin, không bị Android tắt app nền
- Không cần máy tính bật 24/7
- Repo **public** thì GitHub Actions chạy free không giới hạn phút trên runner Linux chuẩn. Repo private chỉ có 2.000 phút/tháng, chạy kiểu này sẽ hết trong vài ngày.

## 1. Chuẩn bị Oracle (làm 1 lần)
1. Tạo VCN + Subnet public trước trên Console
2. Profile > My Profile > API Keys > Add API Key > Generate API Key Pair > Download Private Key
3. Lấy: User OCID, Tenancy OCID, Fingerprint, Region (vd ap-singapore-1)
4. Lấy Subnet OCID, Image ID Ubuntu 24.04 ARM:
```
oci compute image list --all -c <TENANCY_OCID> --operating-system "Canonical Ubuntu" --operating-system-version "24.04" --shape VM.Standard.A1.Flex
```
5. Tạo SSH key: `ssh-keygen -t rsa -b 2048` - chỉ cần public key đưa lên GitHub

## 2. Tạo repo
- Tạo repo **Public** mới trên GitHub, tên ví dụ `oracle-arm-claim`
- Tạo file `.github/workflows/claim.yml` với nội dung file `claim.yml` đính kèm
- Commit + push

## 3. Thêm Secrets (quan trọng - KHÔNG commit key vào code)
Repo > Settings > Secrets and variables > Actions > New repository secret, thêm từng cái:
- `OCI_USER_OCID`
- `OCI_TENANCY_OCID`
- `OCI_REGION` (vd ap-singapore-1)
- `OCI_FINGERPRINT`
- `OCI_PRIVATE_KEY` - dán toàn bộ nội dung file .pem, gồm cả -----BEGIN PRIVATE KEY-----
- `OCI_COMPARTMENT_ID` - thường = Tenancy OCID
- `OCI_SUBNET_ID`
- `OCI_IMAGE_ID`
- `SSH_PUBLIC_KEY` - nội dung file id_rsa.pub (1 dòng)
- `NTFY_TOPIC` (tùy chọn) - tên topic bất kỳ, vd `van-oracle-xyz123`, để nhận thông báo qua app ntfy.sh khi tạo xong

## 4. Bật Actions
Vào tab Actions của repo > bấm "I understand my workflows, go ahead and enable them".
Bấm Run workflow để test 1 lần. Nếu log báo "Out of host capacity" là bình thường, nó sẽ tự thử lại sau 10 phút.

## 5. Để chạy ổn định hơn (khuyến nghị)
Cron mặc định của GitHub không đảm bảo đúng giờ, có thể delay hoặc bị skip khi tải cao.
Cách khắc phục: dùng cron-job.org (free) gọi API workflow_dispatch mỗi 15 phút:
- Tạo token GitHub: Settings > Developer settings > Personal access tokens > Actions: write
- Trên cron-job.org tạo job POST tới:
  `https://api.github.com/repos/<USERNAME>/<REPO>/actions/workflows/claim.yml/dispatches`
  Header: Authorization: Bearer <TOKEN>, Accept: application/vnd.github+json
  Body: `{"ref":"main"}`

## 6. Khi tạo xong
- Vào tab Actions xem log lấy IP, hoặc nhận thông báo ntfy
- Tắt workflow ngay để nó không chạy nữa: Actions > claim.yml > ... > Disable workflow
- SSH: `ssh -i ~/.ssh/id_rsa ubuntu@<IP>`

## Lưu ý
- Giới hạn free mới: 2 OCPU / 12 GB. Script thử 2/12 trước, nếu hết thì thử 1/6 cho dễ trúng.
- Chỉ tạo được ở Home Region.
- GitHub sẽ tự tắt workflow schedule sau 60 ngày repo không có hoạt động - nên commit gì đó hoặc chạy tay 1 lần trước hạn đó.
- Secrets được GitHub che trong log, nhưng đừng bao giờ echo private key ra log.
