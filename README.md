# Assignment-2-Data-cleaning and transformation
# Dataset Cleaning README

## Scope

This guide documents the requested cleaning for the `Dataset` sheet based on the supplied 34-row table. The source has six columns: Product ID, Product Name, Brand Name, Price, Quantity, and Category. It describes recommended actions; the dataset itself is not included in this README.

## 1. Handle missing values

### Price

Three records have blank prices: Sony Headphones (`07-JUN-UK`), Coleman Camping Tent (`14-AUG-US`), and Ray-Ban Sunglasses (`03-JUN-CA`). Look up the price in an authoritative product or transaction source. If it cannot be confirmed, retain a blank/null and flag it for review. Do not enter zero or an average as if it were the actual price.

### Category

Four records have blank categories: North Face Backpack (`22-MAY-US`), Adidas Sneakers (`25-NOV-AU`), Nespresso Coffee Maker (`08-DEC-DE`), and Xiaomi Fitness Tracker (`19-JUL-BR`). Use a trusted product catalog or the organization's category taxonomy to fill these. Reasonable candidate categories are Fashion for Sneakers, Kitchen for Coffee Maker, and Electronics for Fitness Tracker. Backpack is ambiguous; verify it or leave it blank and flag for review rather than assuming a category.

## 2. Correct inconsistent values

### Product Name formatting

The Product Name column mixes lowercase and title case. Standardize names to title case (or the catalog's official spelling), including `laptop` → `Laptop`, `smartphone` → `Smartphone`, and `headphones` → `Headphones`. Apply consistently to the repeated entries as well.

### Category typo

`Electroni` is a truncated/misspelled value. Replace it with `Electronics` for the Sony Headphones, Fitbit Smartwatch, Bose Headphones, and Huawei Smartwatch records. Blank categories are missing values, not typos; handle them using the strategy above.

## 3. Remove exact duplicate rows

There are three repeated full rows (all six fields match):

- Bose Headphones, `16-APR-ES`
- Samsonite Laptop Bag, `21-AUG-CA`
- HP Laptop, `17-JUN-IN`

Remove one copy of each, leaving 31 records, after confirming the rows are exact duplicates across every column. Repeated products with different IDs or attributes are not duplicates.

## 4. Split and merge fields

### Product ID

Split IDs on hyphens. The first two components provide a day and month; the last component is the Country Code. Rename the day/month portion **Manufacturing Date** only if that meaning is confirmed by the data owner; the identifier alone does not prove it is a manufacturing date. Product IDs contain no year, so a complete date cannot be derived from them. Preserve the known date fragment (for example, `28-JAN`) and Country Code (`US`) unless an authoritative year is available. Do not invent a year.

### Product Brand

Create **Product Brand** by combining Brand Name and Product Name, for example `Dell - Laptop`. Keep the original fields available while validating the combined values.

## 5. Number formatting

- Convert nonblank Price values to numeric values and apply USD currency formatting (for example, `$1,000.00`). Keep missing prices blank.
- A `DD-MM-YYYY` format requires a year. Apply it only after the year is obtained from a reliable source; until then, retain the day/month information without fabricating a year.

## 6. Conditional formatting

- Add a data bar or color scale to the numeric Price column. Blank prices should remain blank.
- Add a rule to highlight Category cells whose value is exactly `Electronics`.

## Suggested workflow

1. Keep an untouched copy of the source sheet.
2. Resolve or flag missing prices and categories.
3. Standardize Product Name text and correct `Electroni` to `Electronics`.
4. Remove the three exact duplicate rows.
5. Split Product ID and create Product Brand, preserving source values for checking.
6. Apply currency and date display formats only when the underlying values support them.
7. Add the requested conditional formatting and record unresolved items.
