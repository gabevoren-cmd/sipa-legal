# Sipa — website and public pages

Website, free tools, guides, Privacy Policy, Terms of Use, Consumer Health Data
Privacy, Medical disclaimer, About Sipa's AI and Support for
**Sipa: GLP-1 Pill Tracker**.

Published with GitHub Pages: https://gabevoren-cmd.github.io/sipa-legal/

Generated — do not edit by hand. Everything lives in the app repo
(`apps/sipa/site/`, `apps/sipa/src/settings/docs.ts`, `faq.ts`). Rebuild from
the app repo root, in this order:

    npx tsx apps/sipa/scripts/build-legal-site.mts <this folder>
    npx tsx apps/sipa/scripts/build-site.mts <this folder>
