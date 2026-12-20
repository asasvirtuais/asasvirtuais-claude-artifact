# asasvirtuais-claude-artifact

Runs an app built on the [asasvirtuais framework](https://asasvirtuais.com/framework) inside a Claude artifact, on the artifact's own database (its `db` capability). Rows are shared by everyone who may change the artifact's data, stay between visits and republishes, and arrive live for other viewers.

```sh
npm install asasvirtuais asasvirtuais-claude-artifact zod
```

```ts
// app/db.ts
import { artifactInterface, browserInterface } from 'asasvirtuais-claude-artifact'
import { schema } from './schema'

export const db = artifactInterface(schema, window.claude?.use('db') ?? null, {
  fallback: browserInterface(schema),
})
```

The table middleware and `app/interface.ts` call it as they would any adapter, and `InterfaceProvider` takes the interface's five methods directly. When the view has no database (signed out, a preview, or a viewer who may only read), every method goes to `fallback`, which keeps the rows in that viewer's browser.

Other viewers' changes arrive through `live`, into the index the forms write to:

```tsx
// app/live.tsx
export function LiveCards() {
  const { set, unset } = useCards()
  useEffect(() => db.live('cards', { set, unset }), [])
  return null
}
```

The artifact is bundled into its page. When it outgrows the page, `app/db.ts` becomes another adapter and `app/interface.ts` becomes `app/actions.ts`; the tables, middleware, forms and screens stay as they are.

## License

Asas Virtuais Attribution License (AVAL) 1.0. See [LICENSE](./LICENSE).
