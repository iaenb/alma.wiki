### Academic Year: Start Date
	SELECT	'01/08/' || CAST 
			(CASE
				WHEN MONTH(CURRENT_DATE) IN (8, 9, 10, 11, 12) THEN (YEAR(CURRENT_DATE)-1) 
				ELSE (YEAR(CURRENT_DATE)-2) 
			END AS CHAR) 
	FROM	"Fulfillment"
	
***

### Academic Year: End Date
	SELECT	'31/07/' || CAST
			(CASE
				WHEN MONTH(CURRENT_DATE) IN (8, 9, 10, 11, 12) THEN YEAR(CURRENT_DATE)
				ELSE (YEAR(CURRENT_DATE)-1)
			END AS CHAR)
	FROM	"Fulfillment"