# BrandApply

One-click brand kit apply for freelancers and small marketing teams. Client-side SPA: kit editor, 4 live preview templates, PNG/SVG/HTML export, localStorage persistence.

Love to use. **Try it with love** in the page header and hero jumps straight into the brand kit. The header also has **Hub** and **Wiki** links back to `https://hub.blakeidle.com/` and `https://hub.blakeidle.com/wiki/`. The line under the heading is “Forever when it's love”. The footer places `@bidle` beside `free — love — 4eVr`, then a compact **Connected sites** block linking Hub, Blake Idle Wiki, Design Rival Brief, Axonolgy, Axon Stewardship, G2B USA, TechJelly, and X `@blakeidle` / `@elonmusk`. No account.

## Local preview

```bash
cd /workspace/brandapply-app && python3 -m http.server 8787
# open http://127.0.0.1:8787
```

## One-command deploy (when Vercel + GitHub are reconnected)

```bash
cd /workspace/brandapply-app && npx --yes vercel --prod --yes
```
