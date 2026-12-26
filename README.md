# MyChat

Turns a WhatsApp or Telegram export into a summary card: who writes the most, when the chat is busiest, how fast people reply, the most used emoji, and the longest streak.

Use it at [mychat.nabielherdiana.my.id](https://mychat.nabielherdiana.my.id).

## Privacy

The chat is read inside your browser. There is no server and no account, and the code never sends the file anywhere. The page does load four public libraries from jsDelivr.

## How to use it

1. Export a chat.
   - WhatsApp: open the chat, then Menu, More, Export chat, Without media.
   - Telegram Desktop: open the chat menu, then Export chat history, and choose HTML.
2. Drop the file on the page. It accepts `.txt`, `.html`, `.csv`, and `.zip`.
3. Pick a theme and download the card.

To try it without your own chat, use the files in `samples/`.

## Code

Plain JavaScript with no build step. Chart.js draws the charts, wordcloud2 the word cloud, html2canvas saves the card, and JSZip opens zip exports.

- `scripts/parsers/`: reads each export format
- `scripts/analytics/`: one file per measure
- `scripts/visualization/`: charts

## License

MIT
