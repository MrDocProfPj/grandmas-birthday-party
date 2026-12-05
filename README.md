# Grandma's Birthday Party

One-night group Domino's order picker. Vite + React front end on GitHub Pages, Convex for shared realtime state.

- Group link: https://mrdocprofpj.github.io/grandmas-birthday-party/
- Host link (adds summary + lock): https://mrdocprofpj.github.io/grandmas-birthday-party/?host
- Convex dashboard: https://dashboard.convex.dev/t/pjgoldfish-yahoo-com/grandmas-birthday-party

## Redeploy

```sh
npx convex deploy -y                                   # backend
VITE_CONVEX_URL=https://knowing-guanaco-398.convex.cloud bun x vite build --base=/grandmas-birthday-party/
cd dist && touch .nojekyll && git init -b gh-pages && git add -A && git commit -qm deploy \
  && git push -f https://github.com/MrDocProfPj/grandmas-birthday-party.git gh-pages && cd .. && rm -rf dist/.git
```
