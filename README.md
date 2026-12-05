# vietnote-ota

Bundle OTA (live update) của app VietNote iOS, do `pnpm ota:publish` trong repo chính phát ra.

Mỗi bản là một Release, tag = tên version, có một file `<version>.vnb`. App chỉ dùng bundle khớp sha256 và chữ ký Ed25519 nhúng trong app, nên file ở đây không thể bị thay bằng bản giả.

Không sửa tay repo này.
