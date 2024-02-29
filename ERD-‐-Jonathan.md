## Design
<img width="980" alt="Screenshot 2024-02-29 at 7 33 23 AM" src="https://github.com/jonathanuwg/MLJFurnitureStore/assets/112569246/184a8eff-e52e-4c13-9e4b-6601f8eff4ba">


## SQL queries for verification

### Q1: Add a new customer
`INSERT INTO StoreMember VALUES (1,'fname1', 'lname1', '999-000-0001','m', '1999-01-01' ,'address');`

### Q2: Search for an item by category, style or ID
`SELECT * FROM Furniture WHERE category = "cat" OR style = 'style1' OR ID = 1g;`

### Q3: customer wants to rent 2 Desks and 1 Sofa
`INSERT INTO RentalTransaction VALUES (1, 1, 1, 500.00, '2024-05-05', '2024-01-01');` <br/>
`INSERT INTO RentedFurniture VALUES (1, 2, 2);`<br/>
`INSERT INTO RentedFurniture VALUES (1, 3, 1);`<br/>
`UPDATE Furniture SET quantity = quantity-2 WHERE ID = 2;`<br/>
`UPDATE Furniture SET quantity = quantity-1 WHERE ID = 3;`<br/>

### Q4: Customer returns the 2 desks
`INSERT INTO ReturnTransaction VALUES (1, 1, 1, '2024-04-05');`<br/>
`INSERT INTO ReturnedFurniture VALUES (1, 2, 2);`<br/>
`UPDATE Furniture SET quantity = quantity+2 WHERE ID = 2;`<br/>
