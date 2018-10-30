### First day of week
`SELECT  TIMESTAMPADD(SQL_TSI_DAY,- DAYOFWEEK(MIN(CURRENT_DATE)) + 1, MIN(CURRENT_DATE))`\
`FROM    "Physical Items"`

***

### Last day of week
`SELECT    TIMESTAMPADD(SQL_TSI_DAY, 7-DAYOFWEEK(MAX(CURRENT_DATE)), MAX(CURRENT_DATE))`\
`FROM    "Physical Items"`

***

### Previous Monday as start of week
`SELECT  TIMESTAMPADD(SQL_TSI_DAY,- DAYOFWEEK(MIN(CURRENT_DATE)) - 5, MIN(CURRENT_DATE)) `\
`FROM    "Physical Items"`

***

### Previous Sunday as end of week
`SELECT    TIMESTAMPADD(SQL_TSI_DAY, 7-DAYOFWEEK(MAX(CURRENT_DATE)) - 6, MAX(CURRENT_DATE))`\
`FROM    "Physical Items" `

***
### Academic Year: Start Date
`SELECT	'01/08/' || CAST `
			`(CASE `
				`WHEN MONTH(CURRENT_DATE) IN (8, 9, 10, 11, 12) THEN (YEAR(CURRENT_DATE)-1) `
				`ELSE (YEAR(CURRENT_DATE)-2) `
		`END AS CHAR) `
`FROM	"Fulfillment"`