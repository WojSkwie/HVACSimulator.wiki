Opis komunikacji pomiędzy aplikacją a konwerterem.

|0|1|2|3|4|5|6|7|8|9|10|11|12|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|START|CMD|DATA[0]|DATA[1]|DATA[2]|DATA[3]|DATA[4]|DATA[5]|DATA[6]|DATA[7]|DATA[8]|CRC|STOP|

`START` - bajt startu   
`CMD` - bajt z numerem komendy   
`DATA` - bajty danych   
`CRC` - suma kontrolna   
`STOP` - bajt stopu   

