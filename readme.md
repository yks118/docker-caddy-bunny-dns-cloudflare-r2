# Docker Caddy + Bunny DNS + Cloudflare R2

기존에는 [caddybuilds/caddy-bunny:latest](https://github.com/CaddyBuilds/caddy-bunny/pkgs/container/caddy-bunny) 이미지를 사용하였으나, 필요에의해 Cloudflare R2 로 인증서를 관리하고자 만든 저장소 입니다.  
AI 제미니에게 공개된것중에 없냐고 물어보니, "직접 만들어서 써라!" 라고해서 생성된 저장소로 코드는 제미니가 설정해주었습니다.

## compose.yaml

```yaml
services:
  caddy:
    image: ghcr.io/yks118/docker-caddy-bunny-dns-cloudflare-r2:latest
    container_name: caddy
    restart: unless-stopped
    environment:
      - TZ=Asia/Seoul
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    env_file:
      - .env
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./config:/config
```

## .env

```env
# Bunny DNS
BUNNY_API_KEY=
DOMAIN_1=

# Cloudflare R2
R2_HOST=
R2_BUCKET=caddy-certs
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
```

## Caddyfile

```caddyfile
{
  storage s3 {
    host "{$R2_HOST}"
    bucket "{$R2_BUCKET}"
    access_id "{$R2_ACCESS_KEY_ID}"
    secret_key "{$R2_SECRET_ACCESS_KEY}"
    prefix "caddy-ssl"
    insecure false
  }
}

(bunny_tls) {
  tls {
    dns bunny {env.BUNNY_API_KEY}
  }
}

{$DOMAIN_1}, *.{$DOMAIN_1} {
  import bunny_tls
  reverse_proxy 127.0.0.1:80
}
```
