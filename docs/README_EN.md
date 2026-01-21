# Genshin Impact Wish History Exporter

[中文](../README.md) | English

A tool made from Electron that runs on the Windows 64 bit operating system.

Read the game log or proxy to get the authKey needed to access the game wish history API, and then use the authKey to read the game wish history.

The tool will save the data in the `userData` folder in the current directory and will merge with the local data when a new wish history is obtained.

## Features

### Multiple Data Views

- **Overview** - Display gacha statistics for each banner with pie charts and detailed data cards

  ![Overview](/docs/preview-en.png)

- **5★ Statistics** - Summary view of all 5-star characters and weapons obtained across all banners, sorted by acquisition count

  ![5★ Statistics](/docs/preview-total.png)

- **Timeline View** - Visualize 5-star acquisition history with:
  - Horizontal bar chart showing pull intervals for each 5-star
  - Current pull progress bar with automatic pity adjustment (90 for character banners, 80 for weapon banner)
  - Color gradient indicating proximity to pity
  - Automatic marking of off-banner 5-star characters (limited to character event banners 301/400)

  ![Timeline View](/docs/preview-timeline.png)

- **Table View** - Detailed 5-star records table with:
  - Pagination (default 50 items per page)
  - Sortable by time and pull count
  - Automatic marking of guarantee status and off-banner pulls
  - Color-coded pull counts based on soft pity threshold (63 for weapon banner, 72 for character banners)

  ![Table View](/docs/preview-table.png)

- **Distribution Statistics** - Bar chart showing the distribution of pull counts from 1-90

  ![Distribution Statistics](/docs/preview-distribution.png)

### Sidebar Navigation

- Collapsible sidebar menu for quick view switching
- Automatically saves collapse state to local storage

### Internationalization

- Supports 13 languages: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, German, Spanish, French, Indonesian, Portuguese, Russian, Thai, Vietnamese

Modify the JSON file in the `src/i18n/` directory to translate into the appropriate language.

If you feel that the existing translation is inappropriate, you can send a pull request to modify it at any time.

## Recover data from Excel
https://genshin-gacha-export.danmu9.com

You can export JSON data from an Excel file through this web page, or you can select a End Date on the web page to remove duplicate data.

Copy the downloaded JSON file to the userData folder of the tool to recover the data.

When using web pages, be sure to fill in the correct UID and select the correct language used in the Excel file.

## Usage

1. Unzip after downloading the tool - [Download](https://github.com/biuuu/genshin-wish-export/releases/latest/download/Genshin-Wish-Export.zip)
2. Open the wish history of the game

    ![wish history](/docs/wish-history-en.png)

3. Click the tool's "Load data" button

    ![load data](/docs/load-data-en.png)

    If nothing goes wrong, you'll be prompted to read the data.

    Once loaded, you can switch between different views using the left sidebar:
    - Overview: View pie charts and basic statistics for each banner
    - 5★ Statistics: View all 5-star characters and weapons obtained
    - Timeline View: Visualize 5-star acquisition history and current progress
    - Table View: Detailed list of 5-star records
    - Distribution Statistics: View pull count distribution

If you need to export the data of multiple accounts, you can click the plus button next to it.

Then switch to the new account of the game, open the wish history, and click the "load data" button in the tool.

## Devlopment

```
# install node modules
yarn install

# develop
yarn dev

# Build a program that can run
yarn build
```

## License

[MIT](https://github.com/biuuu/genshin-wish-export/blob/main/LICENSE)

