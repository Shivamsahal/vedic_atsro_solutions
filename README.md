# vedicastrosolutions.in

This site is a static GitHub Pages landing page.

## Enable GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Configure GoDaddy DNS

In the domain's DNS settings, add these records:

| Type | Host | Points to |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `Shivamsahal.github.io` |

After DNS updates propagate, enable **Enforce HTTPS** under **Settings → Pages**.
