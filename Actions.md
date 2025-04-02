## Webhooks

Method: `POST`

Header: `Content-Type: application/json`

Body: 

```ts
type WebhookPayload = {
  entry: {
    id: string;
    publishedAt: Date;
    insertedAt: Date;
    feedId: string;
    title: string | null;
    description: string | null;
    content: string | null;
    author: string | null;
    url: string | null;
    guid: string;
    media: {
      url: string
      type: "photo" | "video"
      preview_image_url?: string
      width?: number
      height?: number
      blurhash?: string
    }[] | null;
  }
  feed: {
    url: string;
    siteUrl: string;
    lastModifiedHeader: string | null;
    etagHeader: string | null;
    errorMessage: null;
    errorAt: null;
    id?: string
    image?: string | null
    description?: string | null
    title?: string | null
    checkedAt: Date;
    ttl?: number | null
    ownerUserId?: string | null
    language?: string | null
  }
  view: number
}
```