# one / godb1essd

**Python Backend Developer** · FastAPI · PostgreSQL · SQLAlchemy

I build REST APIs and test how they handle access restrictions and concurrent requests.

## [Science Platform API](https://github.com/huuuuu777/NAUKA_molodej) [![Backend checks on main](https://github.com/huuuuu777/NAUKA_molodej/actions/workflows/backend.yml/badge.svg?branch=main)](https://github.com/huuuuu777/NAUKA_molodej/actions/workflows/backend.yml)

Students, instructors, and researchers manage research projects through a FastAPI service. Instructors can view student projects. Only the project owner can edit or delete one.

On every push to `main` and every pull request, GitHub Actions starts PostgreSQL, applies Alembic migrations, and runs the pytest suite.

[Source code](https://github.com/huuuuu777/NAUKA_molodej/tree/main/backend/src) · [Migrations](https://github.com/huuuuu777/NAUKA_molodej/tree/main/backend/migrations) · [Permission tests](https://github.com/huuuuu777/NAUKA_molodej/blob/main/backend/tests/test_project_permissions.py)

## [Fuel Transfer API](https://github.com/huuuuu777/information-system-oil-tanks)

What happens when two requests try to move **2,700 m³** and **700 m³** out of a tank that holds **3,000 m³**?

The `POST /tank/transfer` handler locks the tank rows in ID order and checks the available fuel. It updates both balances and records the transfer in one PostgreSQL transaction. A concurrency test checks that exactly one transfer succeeds and the total volume stays at 3,000 m³.

[API routes](https://github.com/huuuuu777/information-system-oil-tanks/blob/main/server/app/routers/tanks.py) · [Transfer logic](https://github.com/huuuuu777/information-system-oil-tanks/blob/main/server/app/services/tank_service.py) · [Concurrency test](https://github.com/huuuuu777/information-system-oil-tanks/blob/main/server/tests/test_transfer_concurrency.py)
