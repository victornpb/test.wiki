# table-cells

## Index:

 * [table-cell-text-detail](#markdown-header-table-cell-text-detail) 
 * [table-cell-thumbnail](#markdown-header-table-cell-thumbnail)
 * [table-cell-progress](#markdown-header-table-cell-progress) 
 * [table-cell-progress-stacked](#markdown-header-table-cell-progress-stacked)
 * [table-cell-icon-detail](#markdown-header-table-cell-icon-detail) 
 * [table-cell-icon-link](#markdown-header-table-cell-icon-link)
 * [table-cell-number-badge](#markdown-header-table-cell-number-badge) 
 * [table-cell-percentage-with-evolution](#markdown-header-table-cell-percentage-with-evolution)
 * [table-cell-side-icons](#markdown-header-table-cell-side-icons)





----

## table-cell-text-detail

![example](https://i.imgur.com/8Q6sxnU.png)

| property | type | description |
|--|--|--|
| **text** | `String` | Main text |
| **detail** | `String` | another text |

---- 

## table-cell-thumbnail

![enter image description here](https://i.imgur.com/GmalrFr.png)

 | property | type | description |
 |--|--|--|
 | **src**                    |  `String`  | url of the thumbnail|
 | **zoom**                |  `String`  | Optional url of the zoomed image |
 | **placeholder**      |  `String`  | Optional |

----

## table-cell-progress

![enter image description here](https://i.imgur.com/AMx7v2a.png)

| property | type | description |
|--|--|--|
| **value** | `Float` | Number from 0.0 to 1.0 |
| **color** | `String` | Class name of the color (success/primary/warning/danger) or rgb, rgba or hex color |
| **striped** | `Boolean` | Optional	Turn it to a striped bar |
| **active** | `Boolean` | Optional	Make the progress bar animated |
| **decimalPlaces** | `Int` | Optional	Number of decimal places to display |

 ----

## table-cell-progress-stacked

![enter image description here](https://i.imgur.com/ByYA4MZ.png)

| property | type | description |
|--|--|--|
| **bars** | `Array` | * **value**    `Float` 					Number from 0.0 to 1.0 |
 | **color** | `String` | Class name of the color (success/primary/warning/danger) or rgb, rgba or hex color |
 | **striped** | `Boolean` | Optional	Turn it to a striped bar |
 | **active** | `Boolean` | Optional	Make the progress bar animated |
 | **decimalPlaces** | `Int` | Optional	Number of decimal places to display |

----
 
## table-cell-icon-detail

![enter image description here](https://i.imgur.com/Nm0v6jb.png)

| property | type | description |
|--|--|--|
| **icon** | `String` | the name of the class icon used in the font-awesome |
| **color** | `String` | Optional				the name of the class for the icon |
| **detail** | `String` | text displayed below the icon. |
| **iconSs** | `String` | Optional				the name of the class icon used in the font-awesome displayed as superscript of the main icon |
| **coloSs** | `String` | Optional 				the name of the class for the superscript icon |

----

## table-cell-icon-link

![enter image description here](https://i.imgur.com/YPOmezR.png)

| property | type | description |
|--|--|--|
| **icon** | `String` | the name of the class icon used in the font-awesome |
| **detail** | `String` | text displayed below the icon. |
| **url** | `String` | URL for link |

----

## table-cell-number-badge

![enter image description here](https://i.imgur.com/stwXogp.png)

| property | type | description |
|--|--|--|
| **number** | `Number` | text displayed on the cell |
| **badgeText** | `String` | aditional text displayed below the main text |
| **badgeColor** | `String` | Optional |
| **title** | `String` | Tooltip text |

----

## table-cell-percentage-with-evolution

![enter image description here](https://i.imgur.com/IaZ6oQi.png)

| property | type | description |
|--|--|--|
| **mainPercentage** | `Number` | Percentage for main data |
| **mainClass** | `String` | (optional) Class for mainData |
| **evolutionPercentage** | `Number` | (optional) Percentage for evolution |
| **evolutionIcon** | `String` | (optional) Font-Awesome icon name |
| **evolutionClass** | `String` | (optional) Class for subscript of evolution |
 
----

## table-cell-side-icons

![enter image description here](https://i.imgur.com/ikUJ0bw.png)

| property | type | description |
|--|--|--|
| **icons** | `Array` | Array for icons |
 *        color        (optional) Color for icon. e.g. Muted, danger, warning, primary...
 *        description  (optional) Tooltip description
 *        icon         Font-awesome icon
 *        name         (optional) Name attribute

----

EOF.