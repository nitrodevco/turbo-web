# Turbo Web

The public site for a [Turbo](..) hotel: people sign in with Discord, which makes them a player the
first time (they choose their name), and press Play to open the client with a fresh login ticket.
It talks to the public API inside the Turbo server (`Turbo:Web`), served under `/api/public` on the
hotel's web host; the admin API is on the same host under `/api/admin`, which this site's nginx
does not pass on.

## Running it

```bash
yarn install
yarn dev        # http://localhost:5175, /api proxied to 127.0.0.1:8090
yarn build      # dist/, static files for any web server
```

The server side needs `Turbo:Web:Enabled`, a Discord application (`Turbo:Web:Discord:ClientId` and
`ClientSecret`, with `<site>/api/public/auth/discord/callback` as its redirect), and the client's address
(`Turbo:Web:ClientUrl`, with `{ticket}`). See `docs/public-site.md`.

## Deploying

Serve `dist/` on the public domain and send its `/api/public/` and `/api/plugins/` to the
`Turbo:WebApi:Url` address (never all of `/api/`: `/api/admin` is the panel's, on its own domain). Every path that isn't a file goes to `index.html`.
The client runs on its own subdomain in a frame; its host must allow being framed by this site.
