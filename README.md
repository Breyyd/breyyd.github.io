# Currículo — GitHub Pages

Site pessoal de currículo, usado também como laboratório de infra (CI/CD, DNS, TLS).

## Fase 1 — HTML puro no GitHub Pages (você está aqui)
- Repositório: `breyyd.github.io` (público)
- Settings > Pages > Source: **GitHub Actions**
- O workflow `.github/workflows/deploy.yml` publica a pasta `public/` a cada push na `main`.

## Fase 2 — Domínio próprio, DNS e HTTPS
1. Registre um domínio (ex.: `mateusalencar.dev` ou `.com.br` no Registro.br).
2. Em Settings > Pages > **Custom domain**, informe o domínio.
3. No painel DNS do domínio, crie:
   - apex (`@`): registros `A` para os IPs do GitHub Pages (listados na documentação do GitHub)
   - `www`: `CNAME` para `breyyd.github.io`
   - (recomendado) verifique o domínio na sua conta: Settings da conta > Pages > Add a domain (registro `TXT`)
4. Marque **Enforce HTTPS** quando o certificado ficar pronto.

Ferramentas para estudar o que está acontecendo:
```bash
dig mateusalencar.dev A +short          # para onde o nome aponta
dig www.mateusalencar.dev CNAME +short
dig +trace mateusalencar.dev            # a resolução desde os root servers
curl -I https://mateusalencar.dev       # cabeçalhos HTTP, redirect, HSTS
openssl s_client -connect mateusalencar.dev:443 -servername mateusalencar.dev </dev/null \
  | openssl x509 -noout -issuer -dates  # quem emitiu o certificado e validade
```
Conceitos: registrador vs servidor DNS autoritativo, TTL e propagação, por que
apex não aceita CNAME, desafio ACME do Let's Encrypt, SNI.

## Fase 3 — Hugo
1. `hugo new site . --force`, escolha um tema (ex.: PaperMod) como submódulo git.
2. Mova o conteúdo para Markdown em `content/` e os dados (experiência, skills)
   para `data/*.yaml` — assim o conteúdo fica separado da apresentação.
3. Troque o CI por um job que **builda** antes de publicar:
   no workflow, antes do upload: instalar o Hugo (`peaceiris/actions-hugo`),
   rodar `hugo --minify` e publicar a pasta gerada.
Conceitos: gerador de site estático, artefatos de build, cache do CI.

## Fase 4 — Automação
- **Pull requests**: rodar o build e a validação em todo PR, publicando só na `main`.
- **Qualidade**: validar HTML (`html5validator`) e links quebrados (`lychee`) no stage `test`.
- **PDF automático**: gerar o PDF do currículo a partir do mesmo YAML no CI, sem telefone.
- **Cabeçalhos de segurança**: testar em securityheaders.com e Mozilla Observatory.
- **Monitoramento**: checar uptime e validade do certificado (ex.: Uptime Kuma no seu Raspberry Pi).
- **Infra como código**: gerenciar os registros DNS com Terraform/OpenTofu (provider do Cloudflare).
