# HugoBlox Lab

Evaluación de HugoBlox como framework para sitios estáticos con CMS.

## Stack

- Hugo Extended 0.161.1
- HugoBlox (blox module) — Page Builder
- Tailwind CSS v4 (built-in via HugoBlox)
- Cloudflare Workers Static Assets
- Sveltia CMS (opcional)

## URLs

- **Producción:** https://hugoblox-lab.pabloib.com
- **Repositorio:** https://github.com/pabloalgo/hugoblox-lab

## Comandos

```bash
pnpm install                    # Instalar dependencias
npx hugo-extended mod get       # Descargar módulos Hugo
npx hugo-extended server        # Dev server
npx hugo-extended --minify      # Build producción
npx wrangler deploy             # Deploy a Cloudflare
```

## Propósito

Lab de evaluación comparativa: HugoBlox vs Hugolify vs otros frameworks Hugo para clientes.
