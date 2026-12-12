# PFYS — Traffic log (Netlify, janela de 24h)

## 2026-12-12
- Total: 93 requests nas últimas 24h (vs 398 ontem; scanners de /.env sumiram).
- Por categoria: browser 57, crawler 12, ai-agent 11, other 11, tooling 1, page-preview 1.
- Status: 200 = 52, 301 = 23, 404 = 10, 304 = 7, 206 = 1. Sem 5xx.
- 404s: /xmlrpc.php (5) e scanners menores.
- Top URLs: https:// / (24), /logo.png (10), /robots.txt (9), www / (8), http:// / (8), http://www / (7), /xmlrpc.php (5), /sitemap.xml (3), /hero-hands.webp (2), /ep-scattered.webp (2).
- Top referrers: vazio (47), o próprio site (29), http apex (6+1), http www (5), https www (5). Sem referrals externos.
- Health-check ao vivo e links externos NÃO verificados (proxy da sessão bloqueia prayersforyoursoul.com, Spotify, etc. com 403). Assets locais referenciados existem no repo. Nenhum link morto detectado.

## 2026-12-11
- Total: 398 requests nas últimas 24h (vs 134 ontem; alta de ~3x).
- Por categoria: browser 338, crawler 35, other 11, ai-agent 6, page-preview 5, tooling 3.
- Status: 404 = 285, 200 = 71, 301 = 39, 206 = 3. Sem 5xx.
- Pico de 404 (285 vs 46 ontem): quase tudo scanner de segredos (/.env em vários caminhos, /.env~, /.env.uat, /xmlrpc.php x7); todos 404, nada exposto.
- Top URLs: / (43), /robots.txt (14), http:// / (12), www / (8), http://www / (7), /xmlrpc.php (7), www /robots.txt (6), /logo.png (4), /ep-overthinking.webp (3), /sitemap.xml (3).
- Top referrers: vazio (357), o próprio site (25), http apex (5+2), www (3+3); 1 referral isolado de 8pw.ru (spam).
- Health-check ao vivo e links externos NÃO verificados (proxy da sessão bloqueia prayersforyoursoul.com, Spotify, etc. com 403). Assets locais referenciados existem no repo. Nenhum link morto detectado.

## 2026-12-10
- Total: 134 requests nas últimas 24h (vs 93 ontem; alta).
- Por categoria: browser 57, other 46, crawler 19, page-preview 7, tooling 3, ai-agent 2.
- Status: 200 = 48, 404 = 46 (pico vs 8 ontem), 301 = 28, 308 = 9, 206 = 2, 304 = 1. Sem 5xx.
- 404s: /xmlrpc.php (8), /favicon.ico (4), /apple-touch-icon.png (4), /apple-touch-icon-precomposed.png (4), sondas /mcp, /api/mcp, /api/mcp/v1, /.well-known/webmcp (2 cada, agentes de IA).
- Top URLs: https:// / (25), /logo.png (13), /robots.txt (12), /xmlrpc.php (8), www / (7), http:// / (6), http://www / (6).
- Top referrers: vazio (106), o próprio site (9), www http/https (6+6), http apex (4+2).
- Health-check ao vivo e links externos NÃO verificados (proxy da sessão bloqueia prayersforyoursoul.com, Spotify, etc. com 403). Assets locais referenciados existem no repo. Nenhum link morto detectado.

## 2026-12-09
- Total: 93 requests nas últimas 24h (vs 84 ontem; leve alta).
- Por categoria: browser 40, crawler 18, other 11, page-preview 11, tooling 10, ai-agent 3.
- Status: 200 = 42, 301 = 38, 404 = 8, 206 = 5. Sem 5xx; 404s = /xmlrpc.php (5), /ads.txt (1) e scanners menores.
- Top URLs: https:// / (22), /robots.txt (15), www / (9), http:// / (9), http://www / (7), /xmlrpc.php (5), www /robots.txt (4).
- Top referrers: vazio (57), o próprio site (12+7), http apex/www (5+5+1), /ads.txt (1).
- Health-check ao vivo e links externos NÃO verificados (curl/WebFetch sem acesso de rede aos hosts; prayersforyoursoul.com precisa estar liberado na rede da sessão). Assets locais referenciados existem no repo. Nenhum link morto detectado.

## 2026-12-08
- Total: 84 requests nas últimas 24h (vs 284 ontem; queda, scanners sumiram).
- Por categoria: browser 46, crawler 21, other 8, tooling 5, ai-agent 3, page-preview 1.
- Status: 200 = 49, 301 = 22, 404 = 12, 206 = 1. Sem 5xx; 404s = /xmlrpc.php (8) e outros scanners menores.
- Top URLs: https:// / (20), /robots.txt (13), /xmlrpc.php (8), /sitemap.xml (7), http:// / (6), www / (5+4), /logo.png (3).
- Top referrers: vazio (48), o próprio site (18), http(s) apex/www (5+4+4+2+1), m.facebook.com (2).
- Health-check ao vivo e links externos não verificados (curl retorna 000, rede da sessão não alcança os hosts); assets locais (ep-*.webp, logo.png, hero-hands.webp) existem no repo. Nenhum link morto detectado.

## 2026-12-07
- Total: 284 requests nas últimas 24h (vs 128 ontem; alta).
- Por categoria: tooling 169, other 48, browser 31, crawler 27, ai-agent 5, page-preview 4.
- Status: 404 = 161, 301 = 60, 200 = 44, 400 = 8, 308 = 7, 206 = 2, 304 = 1, 499 = 1. Sem 5xx; salto de 404s (31 → 161) é scanner/tooling (/wp-admin/install.php 14, /xmlrpc.php 6, .git, .env, /backend, /api).
- Top URLs: https:// / (26), /wp-admin/install.php (14 https + 14 http), /robots.txt (13), http:// / (10), /xmlrpc.php (6), www / (6+6), /sitemap.xml (3).
- Top referrers: vazio (258), o próprio site (6), http(s) apex/www (6+5+5+1), google.com (1). Nenhum referral de Facebook/YouTube/Spotify hoje.
- Health-check ao vivo e links externos não verificados (domínio/hosts externos inacessíveis na rede da sessão, curl retorna 000); assets locais (ep-*.webp, logo.png) existem no repo. Nenhum link morto detectado.

## 2026-12-06
- Total: 128 requests nas últimas 24h (vs 126 ontem).
- Por categoria: browser 75, other 38, crawler 5, ai-agent 4, page-preview 4, tooling 2.
- Status: 200 = 52, 301 = 41, 404 = 31, 206 = 2, 304 = 1, 499 = 1. Sem 5xx; 404s são scanners (/wp-admin/install.php 14 https + 14 http).
- Top URLs: https:// / (25), /wp-admin/install.php (14+14), http:// / (9), /logo.png (8), www / (7+6), /robots.txt (7).
- Top referrers: vazio (91), o próprio site (21), www/apex http(s) (5+5+4+2). Nenhum referral externo (Facebook/YouTube/Spotify) hoje.
- Health-check ao vivo e links externos não verificados (domínio não resolve/bloqueado na rede da sessão); assets locais (ep-*.webp, logo.png) existem todos no repo. Nenhum link morto detectado.

## 2026-12-05
- Total: 126 requests nas últimas 24h (vs 161 ontem).
- Por categoria: browser 57, other 39, ai-agent 12, tooling 7, crawler 6, page-preview 5.
- Status: 200 = 47, 301 = 43, 404 = 22, 304 = 11, 206 = 3. Sem 5xx; 404s são scanners (/wp-admin/install.php 15 https, /xmlrpc.php 5).
- Top URLs: https:// / (25), /wp-admin/install.php (15 https + 15 http), /robots.txt (9), http:// / (9), www / (9+6), /xmlrpc.php (5), /logo.png (4), /ep-invisible.webp (3).
- Top referrers: vazio (79), o próprio site (30), www (6), http www/apex (5+5+1). Nenhum referral externo (Facebook/YouTube/Spotify) hoje.
- Health-check ao vivo e links externos não verificados (domínio não resolve/bloqueado na rede da sessão); nos logs do Netlify / , /robots.txt, /logo.png e ep-invisible.webp responderam sem erro. Assets locais referenciados em index.html existem todos no repo. Nenhum link morto detectado.

## 2026-12-04
- Total: 161 requests nas últimas 24h (vs 122 ontem).
- Por categoria: browser 57, other 38, crawler 28, tooling 18, page-preview 14, ai-agent 6.
- Status: 200 = 61, 404 = 51, 301 = 45, 206 = 2, 304 = 1, 308 = 1. Sem 5xx; 404s são scanners (/wp-admin/install.php 14 https + 14 http, /xmlrpc.php 6, /llms.txt 3, /ads.txt 1).
- Top URLs: https:// / (39), /wp-admin/install.php (14+14), /robots.txt (13), http:// / (12), /xmlrpc.php (6), www / (5+5), /logo.png (5), /llms.txt (3).
- Top referrers: vazio (117), o próprio site (15 + variantes http/www), dataslug.com (3), pricedrone.com (1); sem referral relevante.
- Health-check ao vivo e links externos não verificados (curl/WebFetch: prayersforyoursoul.com não resolve na rede da sessão); assets locais referenciados (logo.png, ep-*.webp) existem no repo. Sem links mortos conhecidos.

## 2026-12-03
- Total: 122 requests nas últimas 24h (vs 183 ontem).
- Por categoria: browser 54, other 38, ai-agent 14, crawler 10, page-preview 5, tooling 1.
- Status: 200 = 45, 301 = 34, 404 = 24, 304 = 11, 499 = 6, 206 = 2. Sem 5xx; 404s são scanners (/wp-admin/install.php 16 https + 16 http, /xmlrpc.php 7).
- Top URLs: https:// / (21), /wp-admin/install.php (16+16), /robots.txt (8), /xmlrpc.php (7), www / (6+6), /logo.png (5), http:// / (5), /hero-hands.webp (4).
- Top referrers: vazio (68), o próprio site (40), variantes http/www do próprio site; sem referral externo.
- Health-check ao vivo e links externos não verificados (curl 000: rede da sessão bloqueia os hosts); assets locais (logo.png, ep-*.webp) todos presentes no repo. Sem links mortos conhecidos.

## 2026-12-02
- Total: 183 requests nas últimas 24h (vs 154 ontem).
- Por categoria: browser 85, other 33, crawler 32, page-preview 26, tooling 6, ai-agent 1.
- Status: 200 = 87, 301 = 66, 404 = 27, 206 = 3. Sem 5xx; 404s são scanners (/wp-admin/install.php 16 https + 16 http).
- Top URLs: https:// / (31), www / (16), /wp-admin/install.php (16+16), http://www / (13), http:// / (11), /logo.png (11), /robots.txt (9), /ep-overthinking.webp (6), /ep-clear-mind.webp (6).
- Top referrers: vazio (117), o próprio site (31), Facebook (~15: ?fbclid 8, m.facebook.com 4, www.facebook.com 3); sem outros referrals externos.
- Health-check ao vivo e links externos não verificados (curl 000: rede da sessão bloqueia os hosts); assets locais (logo.png, hero-hands.webp, ep-*.webp) todos presentes no repo. Sem links mortos conhecidos.

## 2026-12-01
- Total: 154 requests nas últimas 24h (vs 307 ontem).
- Por categoria: browser 61, other 45, ai-agent 18, crawler 16, tooling 12, page-preview 2.
- Status: 200 = 57, 404 = 50, 301 = 45, 206 = 1, 304 = 1. Sem 5xx; 404s são scanners (/wp-admin/install.php 18 https + 18 http, /xmlrpc.php 7).
- Top URLs: https:// / (27), /wp-admin/install.php (18+18), /robots.txt (12), http:// / (11), /xmlrpc.php (7), www / (5+5), /logo.png (4), /ep-courage.webp (3).
- Top referrers: vazio (112), o próprio site (23), variantes http/www do próprio site; sem referral externo relevante.
- Health-check ao vivo e links externos não verificados (curl 000: rede da sessão bloqueia os hosts); assets locais (logo.png, ep-*.webp) todos presentes no repo. Sem links mortos conhecidos.

## 2026-11-30
- Total: 307 requests nas últimas 24h (vs 126 ontem).
- Por categoria: other 237, browser 50, crawler 14, ai-agent 4, tooling 1, page-preview 1.
- Status: 301 = 139, 404 = 133, 200 = 33, 206 = 1, 499 = 1. Sem 5xx; 404s são scanners (/wp-admin/install.php 14 https + 14 http, /.git/config 4, /xmlrpc.php 3, .env, laravel.log, terraform.tfstate, vercel.json).
- Top URLs: https:// / (22), /wp-admin/install.php (14+14), /robots.txt (10), http:// / (9), www / (6+4), /.git/config (4), /xmlrpc.php (3), /sitemap.xml (2).
- Top referrers: vazio (186), variantes http/www do próprio site (5, 4, 4), sem referral externo relevante hoje (Facebook sumiu).
- Health-check ao vivo e links externos não verificados (rede da sessão bloqueia os hosts); assets locais (logo.png, ep-*.webp) todos presentes no repo. Sem links mortos conhecidos.

## 2026-11-29
- Total: 126 requests nas últimas 24h (vs 101 ontem).
- Por categoria: browser 48, other 32, page-preview 23, ai-agent 15, crawler 7, tooling 1.
- Status: 200 = 64, 301 = 42, 404 = 18, 206 = 2. Sem 5xx; 404s são scanners (/wp-admin/install.php 16 https + 16 http).
- Top URLs: https:// / (23), /wp-admin/install.php (16+16), /robots.txt (10), http:// / (8), www / (7+7), /logo.png (5).
- Top referrers: vazio (86), o próprio site (10), link com fbclid vindo do Facebook (8), facebook.com (2), variantes http/www. Primeiros referrals do Facebook (23 page-preview sugere link compartilhado lá).
- Health-check ao vivo e links externos NÃO executados: curl falhou (000, proxy 403) — rede da sessão bloqueia os hosts. Local: todos os assets relativos do index.html existem no repo. Nada quebrado detectado.

## 2026-11-28
- Total: 101 requests nas últimas 24h (vs 182 ontem).
- Por categoria: browser 40, other 37, crawler 11, tooling 9, ai-agent 3, page-preview 1.
- Status: 404 = 37, 200 = 31, 301 = 31, 206 = 1, 499 = 1. Sem 5xx; 404s são scanners (/wp-admin/install.php 15 https + 15 http, /xmlrpc.php 8).
- Top URLs: https:// / (17), /wp-admin/install.php (15+15), /robots.txt (12), /xmlrpc.php (8), http:// / (6), www / (4+4).
- Top referrers: vazio (80), o próprio site (8, xmlrpc), variantes http/www do domínio. Nenhum referral de Spotify/YouTube/Apple/Google.
- Health-check ao vivo e links externos NÃO executados: curl falhou (000) — rede da sessão bloqueia os hosts. Local: todos os assets relativos do index.html existem no repo. Nada quebrado detectado.

## 2026-11-27
- Total: 182 requests nas últimas 24h (vs 95 ontem).
- Por categoria: browser 62, crawler 55, other 27, tooling 19, ai-agent 15, page-preview 3, vazio 1.
- Status: 200 = 83, 301 = 51, 404 = 44, 206 = 2, 304 = 2. Sem 5xx; 404s são scanners (/wp-admin/install.php 12 https + 12 http, wp-includes).
- Top URLs: / (33), /robots.txt (15), /wp-admin/install.php (12+12), /logo.png (10), www / (8), http:// / (8), http://www / (6).
- Top referrers: vazio (119), o próprio site (30), www (8), deploy-preview netlify.app (8). Nenhum referral de Spotify/YouTube/Apple/Google.
- Health-check ao vivo e links externos NÃO executados: curl falhou (000) — rede da sessão bloqueia os hosts. Local: todos os assets relativos do index.html existem no repo. Nada quebrado detectado.

## 2026-11-26
- Total: 95 requests nas últimas 24h (vs 861 ontem — queda forte, volta ao patamar baixo).
- Por categoria: browser 41, other 28, tooling 11, crawler 10, ai-agent 4, page-preview 1.
- Status: 200 = 47, 301 = 29, 404 = 18, 206 = 1. Sem 5xx; 404s são scanners (/wp-admin/install.php 11 https + 11 http, /xmlrpc.php 5).
- Top URLs: https:// / (18), /wp-admin/install.php (11+11), /robots.txt (9), http:// / (7), /xmlrpc.php (5), /logo.png (4), www / (4+4).
- Top referrers: vazio (56), o próprio site (14), deploy-preview netlify.app (8), variantes http/www. Nenhum referral de Spotify/YouTube/Apple/Google.
- Health-check ao vivo e links externos NÃO executados: curl falhou (000) — rede da sessão bloqueia. Local: todos os assets relativos do index.html existem no repo. Nada quebrado detectado.

## 2026-11-25
- Total: 861 requests nas últimas 24h (vs 173 ontem — alta de ~5x, quase tudo scanner).
- Por categoria: other 688, browser 133, crawler 16, tooling 15, ai-agent 7, page-preview 2.
- Status: 301 = 397, 404 = 385, 200 = 78, 206 = 1. Sem 5xx; 404s são scanners (/wp-admin/install.php 13 https + 13 http, /xmlrpc.php 7).
- Top URLs: https:// / (39), http:// / (14), /wp-admin/install.php (13+13), /robots.txt (10), /logo.png (9), www / (8).
- Top referrers: vazio (800, 365 com erro), o próprio site (21), google.com/search?q=prayersforyoursoul.com (14, 13 com erro — checar), variantes http/www do domínio. Nenhum referral de Spotify/YouTube/Apple.
- Health-check ao vivo e links externos NÃO executados: curl falhou (000) — rede da sessão bloqueia. Local: todos os assets relativos do index.html existem no repo. Nada quebrado detectado.

## 2026-11-24
- Total: 173 requests nas últimas 24h (vs 313 ontem — queda de ~45%).
- Por categoria: browser 83, other 31, crawler 20, tooling 19, ai-agent 14, page-preview 5, vazio 1.
- Status: 200 = 88, 301 = 54, 404 = 27, 206 = 4. Sem 5xx, sem pico de 4xx (404s: /wp-admin/install.php, scanners).
- Top URLs: https:// / (28), /robots.txt (14), /wp-admin/install.php (11 https 404 + 11 http), www / (8+6), http:// / (7), /logo.png (7).
- Top referrers: vazio (80), o próprio site (46), binance.com (19, provável spam de referrer), preview de deploy netlify (8). Nenhum referral de Spotify/YouTube/Apple.
- Health-check ao vivo e links externos NÃO executados: curl falhou (host não acessível na rede da sessão). Local: todos os assets relativos do index.html (e hero-hands.webp) existem no repo. Nada quebrado detectado.

## 2026-11-23
- Total: 313 requests nas últimas 24h (vs 841 ontem — queda de ~63%).
- Por categoria: browser 228, other 30, crawler 21, ai-agent 15, page-preview 11, tooling 8.
- Status: 404 = 191, 200 = 62, 301 = 42, 206 = 9. Sem 5xx (404s são scanners).
- Top URLs: https:// / (35), /robots.txt (20), /wp-admin/install.php (11 https + 11 http, todos 404), http:// / (11), www / (6+5), /logo.png (4), /xmlrpc.php (4, 404).
- Top referrers: vazio (260, 185 com erro = scanners), o próprio site (32), variantes http/www do próprio domínio. Nenhum referral de Spotify/YouTube/Apple.
- Health-check ao vivo e links externos NÃO executados: curl e WebFetch falharam (host não resolve na rede da sessão). Local: todos os assets relativos do index.html (e hero-hands.webp) existem no repo. Nada quebrado detectado.

## 2026-11-22
- Total: 841 requests nas últimas 24h (vs 3.202 ontem — pico de scanners passou).
- Por categoria: browser 665, tooling 80, other 58, crawler 34, ai-agent 3, page-preview 1.
- Status: 404 = 343, 200 = 203, 301 = 203, 304 = 92. Sem 5xx.
- Top URLs: https:// / (59), /logo.png (31), ep-invisible/overthinking/clear-mind/courage/scattered/rejection.webp (16 cada), /hero-hands.webp (15), http:// / (11).
- Top referrers: vazio (616, 342 deles com erro/404 = scanners), o próprio site (130), ~10 deploy previews *.netlify.app (8 cada). Nenhum referral de Spotify/YouTube/Apple.
- Health-check ao vivo e links externos NÃO executados: curl falhou (000) para todos os hosts — rede da sessão bloqueia. Local: todos os assets relativos do index.html (e hero-hands.webp) existem no repo. Nada quebrado detectado.

## 2026-11-21
- Total: 3.202 requests nas últimas 24h (vs 851 ontem) — salto de ~3,8x, quase todo scanner.
- Por categoria: sem categoria 2.463, other 642, browser 77, tooling 16, crawler 4.
- Status: 301 = 1.591, 429 = 1.229 (novo; rate-limit sobre scanners buscando backup.zip, dump.rar, database.sql etc.), 404 = 337, 200 = 45. Block reasons: nenhum.
- Top URLs: https:// / (25), http:// / (13), /wp-admin/install.php (12 em https + 12 em http), www / (9), /xmlrpc.php (4), /backup.zip (4).
- Top referrers: vazio (3.138), www.google.com (24), o próprio site (14), http://prayersforyoursoul.com (8), deploy preview *.netlify.app (7). Nenhum referral de Spotify/YouTube/Apple.
- Health-check ao vivo e links externos NÃO executados: curl falhou (000) para o site e todos os hosts externos — rede da sessão bloqueia. Local: todos os assets relativos do index.html existem no repo. Nada quebrado detectado.

## 2026-11-20
- Total: 851 requests nas últimas 24h (vs 806 ontem).
- Por categoria: browser 423, other 343, crawler 51, tooling 29, page-preview 4, ai-agent 1.
- Status: 404 = 628 (74%), 200 = 149, 301 = 62, 304 = 12 — de novo scanner sem referrer (ex.: /wp-admin/install.php ×12 em https + ×12 em http).
- Top URLs: / (64), http:// / (20), /logo.png (13), www / (12), /robots.txt (11), ep-rejection/invisible/overthinking.webp (10 cada).
- Top referrers: vazio (730), o próprio site (71), http://prayersforyoursoul.com (9), www (7), deploy previews *.netlify.app (7 cada), facebook.com (2). Nenhum referral de Spotify/YouTube/Apple.
- Health-check ao vivo e links externos NÃO executados: prayersforyoursoul.com e hosts externos bloqueados pela rede da sessão. Local: todos os assets relativos do index.html existem no repo. Nada quebrado detectado.

## 2026-11-19
- Total: 806 requests nas últimas 24h.
- Por categoria: browser 698, tooling 63, other 32, crawler 13.
- Status: 404 = 569 (71%), 200 = 192, 301 = 38, 304 = 7 — pico de 404 sem referrer, padrão de scanner (ex.: /wp-admin/install.php ×11 em https).
- Top URLs: / (60), /logo.png (25), http:// / (12), /wp-admin/install.php (11+11), ep-scattered/clear-mind/courage.webp (7 cada).
- Top referrers: vazio (654), o próprio site (86), http://prayersforyoursoul.com (8), www (7), URLs de deploy preview *.netlify.app (vários, 7 cada). Nenhum referral de Spotify/YouTube/Apple.
- Health-check ao vivo NÃO executado: domínio bloqueado pela política de rede da sessão (403 do proxy). Verificação local: todos os assets relativos do index.html existem no repo.
