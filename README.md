# Germany Plant Based CPG Brands CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `food-cpg-brand-lists` catalog, covering **43,535 verified records** in the full dataset.

* **Full downloadable CSV dataset (43,535 rows):** [https://specstream.ai/data/food-cpg-brand-lists/plant-based-foods-and-beverages-products-in-germany](https://specstream.ai/data/food-cpg-brand-lists/plant-based-foods-and-beverages-products-in-germany)
* **Browse all food cpg brand lists datasets:** [https://specstream.ai/data/food-cpg-brand-lists](https://specstream.ai/data/food-cpg-brand-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai](https://specstream.ai)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
```

## Schema

| Column | Description |
| --- | --- |
| `Product Name` | Structured field from the live SpecStream food cpg brand lists dataset |
| `Brand` | Structured field from the live SpecStream food cpg brand lists dataset |
| `Barcode` | Structured field from the live SpecStream food cpg brand lists dataset |
| `Category` | Structured field from the live SpecStream food cpg brand lists dataset |
| `Country` | Structured field from the live SpecStream food cpg brand lists dataset |
| `Nutri Score` | Structured field from the live SpecStream food cpg brand lists dataset |
| `Labels` | Structured field from the live SpecStream food cpg brand lists dataset |
| `Source` | Structured field from the live SpecStream food cpg brand lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/food-cpg-brand-lists)
