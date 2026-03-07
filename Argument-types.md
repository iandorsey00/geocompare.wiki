## `comp` (component/compound)

Used by:

```bash
geocompare query top <comp>
geocompare query bottom <comp>
geocompare export rows "<comp_or_category> ..."
```

`comp` values can represent:

- Components: raw values from source data (`c`)
- Compounds: derived ratios/percentages (`cc`)

### Supported comps and data types

| Comp | Description | Valid `data_type` |
|---|---|---|
| `population` | Total population | `c` |
| `population_density` | Population density | `cc` |
| `land_area` | Land area (square miles) | `c` |
| `white_alone` | White alone | `c` or `cc` |
| `white_alone_not_hispanic_or_latino` | White alone, not Hispanic/Latino | `c` or `cc` |
| `black_alone` | Black alone | `c` or `cc` |
| `asian_alone` | Asian alone | `c` or `cc` |
| `other_race` | Other race | `c` or `cc` |
| `hispanic_or_latino` | Hispanic or Latino | `c` or `cc` |
| `population_25_years_and_older` | Population age 25+ | `c` or `cc` |
| `bachelors_degree_or_higher` | Bachelor’s degree or higher | `c` or `cc` |
| `graduate_degree_or_higher` | Graduate degree or higher | `c` or `cc` |
| `per_capita_income` | Per-capita income | `c` |
| `median_household_income` | Median household income | `c` |
| `median_year_structure_built` | Median year housing built | `c` |
| `median_rooms` | Median rooms | `c` |
| `median_value` | Median housing value | `c` |
| `median_rent` | Median rent | `c` |

### Categories (for `export rows`)

| Category | Expands to |
|---|---|
| `:geography` | `land_area` |
| `:population` | `population`, `population_density` |
| `:race` | `white_alone`, `white_alone_not_hispanic_or_latino`, `black_alone`, `asian_alone`, `other_race`, `hispanic_or_latino` |
| `:education` | `population_25_years_and_older`, `bachelors_degree_or_higher`, `graduate_degree_or_higher` |
| `:income` | `per_capita_income`, `median_household_income` |
| `:housing` | `median_year_structure_built`, `median_rooms`, `median_value`, `median_rent` |

## `display_label`

Used by:

```bash
geocompare query profile "DISPLAY_LABEL"
geocompare query similar "DISPLAY_LABEL"
geocompare query similar-app "DISPLAY_LABEL"
geocompare query nearest "DISPLAY_LABEL"
geocompare export profile "DISPLAY_LABEL"
```

A display label is the exact place name string, for example:

- `New York city, New York`
- `Bethesda CDP, Maryland`

If unsure, run `geocompare query search "name"` first.

## `context`

Used by:

```bash
-c CONTEXT
--context CONTEXT
```

Supported forms:

- `universe+`
- `universe+group`
- `group`

### Universes

- `states` / `s`
- `counties` / `c`
- `places` / `p`
- `cbsas` / `cb`
- `urbanareas` / `u`
- `zctas` / `z`

Examples:

- `states+`
- `counties+ut`
- `p+md:montgomery`
- `zctas+9`
- `ca`
- `ca:losangeles`

## `filter`

Used by:

```bash
-f FILTER
--geofilter FILTER
--filter FILTER
```

Syntax:

```text
comp:operator:value[:data_type][+comp:operator:value[:data_type]...]
```

Operators:

- `gt`
- `gteq`
- `eq`
- `lteq`
- `lt`

Examples:

```bash
geocompare query top median_rooms -f population:gteq:100000+median_rent:lteq:1000 -c p+
geocompare query top population -f graduate_degree_or_higher:gteq:150000:c -c p+
```

## `n`

Used by:

```bash
-n N
```

`N` controls number of rows returned (default is command-specific, usually 15).
