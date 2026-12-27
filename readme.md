# Docker Caddy + Bunny DNS + Cloudflare R2

기존에는 [caddybuilds/caddy-bunny:latest](https://github.com/CaddyBuilds/caddy-bunny/pkgs/container/caddy-bunny) 이미지를 사용하였으나, 필요에의해 [Cloudflare R2](https://www.cloudflare.com/products/r2/) 로 인증서를 관리하고자 만든 저장소 입니다.  
[AI 제미니](https://gemini.google.com/)에게 공개된것중에 없냐고 물어보니, "직접 만들어서 써라!" 라고해서 생성된 저장소로 코드는 제미니가 설정해주었습니다.  
아래 내용들은 제가 직접 운영중인 서버 기준으로, 작동이 검증된 상태입니다.  
어디까지나 샘플 코드이니, 운영 환경에 맞춰서 적용해주시기 바랍니다.  
[Bunny DNS](https://bunny.net/dns/) 모듈만 올라가있기 때문에, 다른 DNS 는 작동하지 않습니다.  
아마도 [Caddy](https://github.com/caddyserver) + [Bunny DNS](https://bunny.net/dns/) + S3 호환 API 에서만 작동합니다.  
[AI 제미니](https://gemini.google.com/) 왈 `linux/amd64` 및 `linux/arm64` 에서 정상적으로 작동한다고 합니다.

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
S3_HOST=
S3_BUCKET=caddy-certs
S3_ACCESS_KEY_ID=
S3_SECRET_ACCESS_KEY=
```

## Caddyfile

```caddyfile
{
  storage s3 {
    host "{$S3_HOST}"
    bucket "{$S3_BUCKET}"
    access_id "{$S3_ACCESS_KEY_ID}"
    secret_key "{$S3_SECRET_ACCESS_KEY}"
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
