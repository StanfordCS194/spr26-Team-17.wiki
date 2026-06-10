# Spotify — SDK Integration

The smallest end-to-end host. [`src/personalization/schemas.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/spotify-react-web-client/src/personalization/schemas.ts):

```ts
const fonts = defineFonts({ 'spotify-mix': {…} }, { defaultKey: 'spotify-mix' });
export const ThemeSchema = z.object({
  tokens: defineTokens({ bg:'#121212', accent:'#1db954', … }),  // Spotify palette
  fontFamily: fonts.schema,
});
```

[`host.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/spotify-react-web-client/src/personalization/host.ts) calls `defineHost`; `App.tsx` mounts `<PersonalizationRoot>` + `<ChatPanel>`. See [Getting Started](Getting-Started).
