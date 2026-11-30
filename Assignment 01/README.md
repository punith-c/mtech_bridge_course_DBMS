# DBMS Assignment 1 - CampusBites ERD

**Student:** Punith C  |  **Course:** DBMS and SQL Laboratory, REVA University
**Topic:** Building an ERD from business requirements

## Files
| File | Content |
|---|---|
| `PGCET2701355_Punith_ERD.pdf` | Rule table (Step 1), ER diagram, validation matrix (Step 3), questions and reflection (Step 4) |
| `PGCET2701355_Punith_ERD.drawio` | Editable diagram (open in diagrams.net / draw.io) |
| `PGCET2701355_Punith_ERD.png` | Preview image of the diagram |

## Design summary
- **10 entities:** Restaurant, MenuItem, Customer, Address, Order, OrderItem (weak), Rider, Payment, Rating, PromoCode
- **Weak entity:** OrderItem, with the identifying relationship (double diamond) Order `contains` OrderItem
- **M:N relationship:** Order `includes` MenuItem (dashed diamond), realised through OrderItem
- **Unary relationship:** Rider `refers` Rider, roles: referrer / referred
- **Relationship attributes:** OrderItem has quantity and price_at_time
- No foreign keys are drawn inside any rectangle; the legend explains the notation.

## Assumptions
Address (type, details) and PromoCode (discount) attributes are assumed; see the questions for the owner in the PDF.
