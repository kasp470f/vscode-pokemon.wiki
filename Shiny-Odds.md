You can configure how often shiny Pokémon appear when Pokémon are spawned.

`vscode-pokemon.shinyOdds` uses a **1 in N** chance for shiny Pokémon.

- Lower numbers make shinies more common
- Higher numbers make shinies rarer
- The minimum value is `1`
- The default value is `8192`

### Using VS Code Settings

You can change this setting directly in VS Code:

1. Open Settings (`Ctrl+,` on Windows/Linux or `Cmd(⌘)+,` on MacOS)
2. Search for `vscode-pokemon.shinyOdds`
3. Set your preferred number in the **Shiny Odds** field

### Using settings.json

You can also configure shiny odds in `settings.json`:

```json
{
  "vscode-pokemon.shinyOdds": 8192
}
```

Examples:

- **`1`**: Every spawned Pokémon is shiny
- **`64`**: Very frequent shinies
- **`512`**: Common shiny encounters
- **`4096`**: Rare shiny encounters
- **`8192`**: Default behavior

**Note:** This setting only affects newly spawned Pokémon. Existing Pokémon are not re-rolled automatically when you change this value.
