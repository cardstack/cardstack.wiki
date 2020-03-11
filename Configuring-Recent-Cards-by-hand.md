If you want to show off a demo of some cards you made, it's a good idea to have an easy way to restore them if your browser restarts.

## Save and restore recent cards

- In the browser console, `localStorage.recentCardIds` will return an encoded string like `"[\"local-hub::new-card-8155401\",\"local-hub::brtegawe\",\"local-hub::errgwes\"]"`. Save this somewhere.
- If these cards are missing later after a browser restart, cache clear, etc, `localStorage.setItem('recentCardIds', "[\"local-hub::new-card-8155401\",\"local-hub::brtegawe\",\"local-hub::errgwes\"]")` will put the cards back. Refresh the page to see your cards listed under "Recent" again.

## If you need to remove a card
`setItem` will always totally replace the array of saved Cards, so get the string with `localStorage.recentCardIds`, and use setItem on the array of cards you want to keep. i.e. `localStorage.setItem('recentCardIds', "[\"local-hub::new-card-8155401\"]")`. Keep an eye on those quotation marks.
