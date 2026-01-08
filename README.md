# Map Web with Docker

Trang web hiển thị Google Maps (Embed API) và chạy bằng Docker.

## Run with Docker

```bash
docker build -t map-web .
docker run -p 8080:80 map-web
