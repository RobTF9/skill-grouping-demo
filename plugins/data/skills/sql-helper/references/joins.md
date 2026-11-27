# Joins

- Use an inner join when each row must have a match.
- Use a left join when the row must stay, also without a match.
- Name each join key in the `ON` clause. Do not join with `USING` on wide tables.
- Count the rows before and after the join. A larger count means the key is not unique.
- Filter a left join in the `ON` clause, not in `WHERE`. A filter in `WHERE` removes the rows without a match.
