# Fynda 0.7

## Purpose

Fynda shows the price of an IKEA product in Belgium, Germany, France and the Netherlands.
The lowest price is at the top.

"Fynda" is a Swedish word. It means "to find a bargain".

This project is not affiliated with IKEA.

## Open the page on a Mac

1. Download `index.html`.
2. Double-click the file. It opens in the browser.

An internet connection is necessary. No installation is necessary.

## Find a product

1. Type a product name in the search box. You can use English or Dutch words.
2. Scroll in the box to see more products. The size of the box does not change.
3. Select a product from the list. As an alternative, push **Enter** to open the first product.

You can also paste an item number (for example, `202.758.14`) or the address of an IKEA product page.

## Read the card

| Item | Meaning |
| --- | --- |
| Yellow price | This is the lowest price. If all prices are the same, no price is yellow. |
| Circle | This is an available colour. Select it to see the prices of that colour. If there are many circles, scroll sideways. |
| Not sold | The search of that country does not show the product. |
| Try again | That country did not answer. Select the row to ask again. |

If a country does not answer, no price is yellow. The price that is missing can be the lowest price.

Select a price to open the product page of that country.

## Size of the page

The page always fits in the window. In a low window, the empty space, the line and the photo become smaller.
In a very low window, the full page becomes smaller.

## Install the page on GitHub

1. Make a new public repository on GitHub. Give it the name `fynda`.
2. Upload `index.html` and `README.md` to the repository.
3. Open **Settings > Pages**.
4. Set **Source** to **Deploy from a branch**.
5. Set the branch to **main** and the folder to **/ (root)**.
6. Select **Save**.
7. Wait for one or two minutes.
8. Open the address that GitHub shows on the **Pages** screen.

## Technical data

- The page gets prices directly from `sik.search.blue.cdtapps.com`. This is not an official IKEA service for developers. IKEA can change it or stop access to it.
- The page keeps answers for 30 minutes. Load the page again to get new prices.
- The page does not save personal data.
- The page gets its font from Google Fonts.
