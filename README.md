# Production material cost variance

> Synthetic case study. The data is fictional. The Python recomputation lives in [production-variance-python](https://github.com/fadyrafat2001/production-variance-python); this repo holds the Excel support file and the Power BI draft (not tested, see "Power BI status").

## Business question
How do price and usage explain material cost variance at actual production output?

## Key findings
36 orders, 72 material rows, 3 products, July to September 2026.

| | EGP |
|---|---|
| Price variance | 256,311.44 |
| Usage variance | 182,638.08 |
| **Total adverse variance** | **438,949.52** |

- **September drives it:** EGP 327,688 (13.3% over standard), against 76,366 in July (3.1%) and 34,896 in August (1.4%).
- **Panel C is the problem product:** 7.5% over standard, and its usage variance (121,812) is more than the other two products combined.
- **Resin is 82% of the variance** (EGP 358,733), mostly price. Filler has the higher rate (7.1%), mostly usage.

![By product](images/variance_by_product.svg)
![By month](images/variance_by_month.svg)
![By material](images/variance_by_material.svg)

## Method
- Standard allowed kg = actual output units x standard kg per unit.
- Price variance = actual kg x (actual price - standard price). It uses consumed material, not purchases.
- Usage variance = (actual kg - standard allowed kg) x standard price.
- Total variance = actual cost - standard cost. Price + usage = total on every row.

## Validation
The figures above were recomputed independently in `production-variance-python`, whose script asserts them against the Excel support file and checks that price + usage = total on every row.

## What I would check next
1. September resin purchasing: contract change or spot buying?
2. Panel C usage: scrap, yield or recipe drift.
3. Review standard prices if the September level persists.

## Limits
Labour and overhead are excluded. This is not a full production cost study. All numbers come from a designed synthetic scenario.

## Files
`Power_BI_Synthetic_Inputs.xlsx`, `Excel_Support.xlsx`, `Queries.pq`, `Measures.dax`, `Power_BI_Build_Review.txt`, `production-material-variance.pbix` draft, `images/` (charts copied from the Python repo).

## Power BI status
A generated `.pbix` draft is included. It has not been opened or tested in Power BI Desktop, and the M and DAX have not been run there. The figures in this README come from the Python recomputation, not from Power BI.

---
Synthetic data, prepared with assistant support. Not prior independent work and not a real company engagement. No employer or customer data is included.
