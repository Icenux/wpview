# wpview

Touch-first photo viewer and editor. A standalone frontend plugin with no API,
no fetch and no permission logic. wpview emits intent (`onRate`, `onEdit`,
`onDelete`, …) and the consumer owns the policy. See
[`CONTRACT.md`](./CONTRACT.md).

![wpview playground — an open photo with rating stars, favorite, tags and a toolbar (rotate/crop/slideshow/info/delete/settings)](./docs/screenshot-viewer.png)

Screenshot from `playground/` — capability-gated toolbar, optimistic rating,
removable tag chips, favorite.

## Installation

```bash
npm install wpview
# or
bun add wpview
# or
pnpm add wpview
yarn add wpview
```

`react` and `react-dom` (18 or 19) are peer dependencies; your app provides them.

```tsx
import { useState } from 'react';
import { WpView, type ViewerItem } from 'wpview';
import 'wpview/style.css';

const items: ViewerItem[] = [
  { id: '1', thumbSrc: '/thumbs/1.jpg', fullSrc: '/photos/1.jpg' },
  { id: '2', thumbSrc: '/thumbs/2.jpg', fullSrc: '/photos/2.jpg' },
];

export function Viewer({ onClose }: { onClose(): void }) {
  const [index, setIndex] = useState(0);
  return (
    <WpView items={items} index={index} itemState={{}} onIndexChange={setIndex} onClose={onClose} />
  );
}
```

Everything else (rating, tags, edit, delete, …) is opt-in through props and events, see
[`CONTRACT.md`](./CONTRACT.md).

## Development

```bash
npm install
npm run dev        # playground against mock data, no backend
npm test           # Vitest + Testing Library
npm run typecheck
npm run lint
npm run build      # Vite library mode -> dist/ (ESM + .d.ts)
```

## Releasing

Bump `version` in `package.json` in a pull request (`npm version --no-git-tag-version patch|minor|major`).
After it is merged, publish a GitHub release whose tag is that version (e.g. `0.2.0`). The *Publish to npm*
workflow checks that the tag matches `package.json`, runs the tests, builds and publishes the package with
provenance.

## License

[MIT](./LICENSE)
