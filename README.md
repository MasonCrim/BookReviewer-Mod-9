
BookReviewer is a web application that allows users to manage and share their thoughts on books they’ve read. The app lets users add new books, write reviews, edit or delete them, and view details such as ratings and genres. 
---

## Project Plan

| Week | Concept | Feature | Goal | Acceptance Criteria | Evidence in README.md | Test Plan |
|------|----------|----------|------|----------------------|-----------------------|------------|
| **10** | **Modeling** | Create `Book` and `Review` entities with relationships | Define the data model so books can have multiple reviews. | - [ ] `Book` and `Review` tables created <br> - [ ] One-to-many relationship works <br> - [ ] Migrations applied successfully | Implemented code; screenshots of tables and ER diagram; 200-word write-up | Run migrations; check database schema |
| **11** | **Separation of Concerns / Dependency Injection** | Add `IBookService` and `IReviewService` | Move logic out of controllers into separate service classes. | - [ ] Interfaces defined <br> - [ ] Services registered in DI container <br> - [ ] Controllers use constructor injection | Implemented code; README explanation; screenshots showing DI setup | Call endpoints; verify data is handled correctly via services |
| **12** | **CRUD** | Implement Create, Read, Update, Delete operations for books and reviews | Allow users to manage books and reviews through UI and API. | - [ ] Forms/pages display correctly <br> - [ ] Validation works <br> - [ ] Changes persist in DB | Implemented code; README write-up; screenshots of working forms and DB entries | Add, edit, delete data and confirm updates in the database |
| **13** | **Diagnostics** | Add `/healthz` and `/readyz` endpoints | Let the app report its own status and database connectivity. | - [ ] `/healthz` returns “Healthy” <br> - [ ] `/readyz` confirms DB connection | Implemented code; screenshots of endpoint responses; README summary | Temporarily stop DB and observe endpoint response |
| **14** | **Logging** | Log all CRUD actions with structured information | Keep an activity record whenever a book or review is added, edited, or deleted. | - [ ] Log entries created for each action <br> - [ ] Logs include timestamps, user, and entity IDs | Implemented code; README write-up; sample log screenshots | Perform CRUD actions; check logs for correct entries |
| **15** | **Stored Procedures** | Create stored procedure `GetTopRatedBooks` | Display the top 5 highest-rated books using a stored procedure. | - [ ] Stored procedure created in DB <br> - [ ] App calls and displays results correctly | Implemented code; screenshots of SP definition and output; README explanation | Execute SP in SQL and through the app; compare results |
| **16** | **Deployment** | Deploy the app to Azure App Service | Make the app publicly accessible in a live environment. | - [ ] Azure App Service created <br> - [ ] App runs successfully online <br> - [ ] `/healthz` reachable | Implemented code; public URL; screenshots; README write-up | Visit deployed URL; verify app and endpoints function correctly |

---

##  Testing Strategy

### Unit Testing
- Test methods in `IBookService` and `IReviewService` for correct CRUD logic.  
- Validate relationships between `Book` and `Review` entities.

### Integration Testing
- Verify controller endpoints for creating and editing books/reviews.  
- Check that actions trigger appropriate logs.

### Manual Testing
- Access `/healthz` and `/readyz` to confirm status endpoints work.  
- Perform CRUD operations and confirm database changes and logs.

---

##  Evidence and Documentation Plan
Each week, the README will be updated with:
- Screenshots of code, UI, and database tables  
- A short 200-word reflection/write-up describing implementation and challenges  
- Links to specific commits and files showing changes  
- Visual confirmation
