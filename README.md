# 🇩🇿 Algerian Products Dataset

**A public dataset of commercial products from the Algerian market.**

Algerian Products Dataset is a structured collection of product information, including product names in Arabic and French, categories, brands, attributes, and associated product images.

The goal is to provide a useful resource for developers, researchers, students, and businesses working on projects related to the Algerian market.

---

## 📦 Dataset Contents

| File / Directory | Description |
|---|---|
| `products.json` | Complete product dataset in JSON format. |
| `products.jsonl` | Product dataset in JSON Lines format (one product per line). |
| `products.csv` | Product dataset in CSV format. |
| `stats.json` | Dataset statistics and summary information. |
| `images/` | Product images referenced by the dataset. |

## 📋 Data Structure

Each product is represented by a structured record containing the following fields:

| Field | Description |
|---|---|
| `id` | Unique product identifier. |
| `name` | Product name. |
| `name_ar` | Product name in Arabic. |
| `brand` | Product brand. |
| `barcode` | Product barcode. |
| `categories` | List of product categories. |
| `description` | Product description. |
| `description_ar` | Product description in Arabic. |
| `net_content` | Net product content. |
| `unit` | Measurement unit. |
| `origin_country` | Country of origin. |
| `ingredients` | Product ingredients. |
| `storage` | Storage instructions. |
| `precautions` | Product precautions. |
| `allergens` | Allergen information. |
| `attributes` | Additional product attributes. |
| `price_dzd` | Price in Algerian dinars (DZD). |
| `images` | Relative paths to associated product images. |

**Note:** Missing or unavailable values are represented by `null`. The `attributes` field may be an empty object when no additional attributes are available.


## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/sarahbdmz/algerian-products-dataset.git
cd algerian-products-dataset
```

### **Using Python**

**JSON**

```python
import json

with open("products.json", "r", encoding="utf-8") as f:
    products = json.load(f)

print(f"Total products: {len(products)}")
```

**JSONL**

```python
import json

with open("products.jsonl", "r", encoding="utf-8") as f:
    products = [json.loads(line) for line in f]
```

**CSV**

```python
import pandas as pd

df = pd.read_csv("products.csv")
print(df.head())
```

### **Accessing Product Images**

Image paths are relative to the repository root.

```python
image_path = "images/0e3af309d34d1aa5d630.jpg"
```

## 💡 Potential Use Cases

- Product recognition and image classification.
- Barcode detection and OCR applications.
- E-commerce platforms and product catalogues.
- Inventory and stock management systems.
- Machine learning and computer vision research.
- Applications targeting the Algerian retail market.

## 🤝 Contributions

Contributions and suggestions are welcome!

You can help improve the dataset by:

- Adding new products.
- Correcting existing product information.
- Providing missing product details.
- Improving product categorization.
- Reporting errors, duplicates, or inconsistencies.

## 📊 Data Quality

The dataset may contain incomplete product records. Some products may not have a barcode, brand, description, price, or other optional information.

Product information should be validated before being used in production applications.

## 🌍 Public Access

This repository is publicly accessible to developers, researchers, students, and anyone interested in exploring or working with product data from the Algerian market.

If you use this dataset in your projects, mentioning or linking to this repository is appreciated.

---

**Made to support the Algerian developer and research community.** 🇩🇿
