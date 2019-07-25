### Backend Routes

#### HTML
* `GET / StaticPagesController#root`

#### API Endpoints

##### **`users`**
* `GET /api/users - returns a set of users `
* `POST /api/users - sign up`

#### **`session`**
* `POST /api/session - log in`
* `DELETE /api/session - log out`

#### **`treks`**
* `GET /api/treks - returns relevant trek (filtered by data/params)`
* `GET /api/treks/:id - returns a trek`
* `POST /api/treks - creates a trek`
* `PATCH /api/treks/:id - edit a trek`
* `DELETE /api/treks/:id - remove a trek`

#### **`workouts`**
* `GET /api/workouts - returns relevant workout (filtered by data/params)`
* `GET /api/workouts/:id - returns a workout`
* `POST /api/workouts - creates a workout`
* `PATCH /api/workouts/:id - edit a workout`
* `DELETE /api/workouts/:id - remove a workout`

#### **`comments`**
* `GET /api/comments - returns relevant comments (filtered by data/params)`
* `POST /api/comments - creates a comments`
* `PATCH /api/comments/:id - edit a comments`
* `DELETE /api/comments/:id - remove a comments`