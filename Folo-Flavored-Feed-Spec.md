## Feed definition in Folo

```ts
type FeedModel = {
    url: string;
    image: string | null;
    description: string | null;
    title: string | null;
    siteUrl: string | null;
    lastModifiedHeader: string | null;
    etagHeader: string | null;
    ttl: number | null;

    // internal
    id: string;
    checkedAt: Date;
    errorMessage: string | null;
    errorAt: Date | null;
    ownerUserId: string | null;
    language: string | null;
    migrateTo: string | null;
}

type EntryModel = {
    guid: string;
    publishedAt: Date;
    description: string | null;
    title: string | null;
    content: string | null;
    author: string | null;
    url: string | null;
    categories: string[] | null;
    authorUrl: string | null;
    authorAvatar: string | null;
    attachments: {
        url: string
        duration_in_seconds?: number
        mime_type?: string
        size_in_bytes?: number
        title?: string
    }[] | null;
    extra: {
        links?: {
            url: string
            type: string
            content_html?: string
        }[]
    } | null;
    media: {
        url: string
        type: "photo" | "video"
        preview_image_url?: string

        // internal
        width?: number
        height?: number
        blurhash?: string
    }[] | null;

    // internal
    id: string;
    insertedAt: Date;
    feedId: string;
    language: string | null;
}
```

## Convert from JSON Feed

## Convert from RSS

## Convert from Email

## Convert from Webhook