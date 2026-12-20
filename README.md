<p align="center">
  <img src="./midnight.png" width="100%" alt="one / godb1essd — Python Backend Developer"><br>
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/huuuuu777/huuuuu777/main/tech-mobile.svg">
    <img src="./tech.svg" width="100%" alt="Python, FastAPI, PostgreSQL, SQLAlchemy, Docker, pytest">
  </picture>
</p>

<p align="center">I build REST APIs in Python and test how they handle permissions and concurrent requests.</p>

<a href="https://github.com/huuuuu777/NAUKA_molodej"><img src="./science.svg" width="100%" alt="Science Platform API — Access control"></a>

Students, instructors, and researchers manage research projects through FastAPI. Instructors can view student projects, but only the owner can edit or delete a project.

On every push to `main` and every pull request, GitHub Actions applies Alembic migrations to PostgreSQL and runs pytest.

[Source code](https://github.com/huuuuu777/NAUKA_molodej/tree/main/backend/src) · [Migrations](https://github.com/huuuuu777/NAUKA_molodej/tree/main/backend/migrations) · [Permission tests](https://github.com/huuuuu777/NAUKA_molodej/blob/main/backend/tests/test_project_permissions.py) &nbsp; [![Backend checks on main](https://github.com/huuuuu777/NAUKA_molodej/actions/workflows/backend.yml/badge.svg?branch=main)](https://github.com/huuuuu777/NAUKA_molodej/actions/workflows/backend.yml)

<a href="https://github.com/huuuuu777/information-system-oil-tanks"><img src="./transfer.svg" width="100%" alt="Fuel Transfer API — Database transactions"></a>

Two requests try to transfer **2,700 m³** and **700 m³** from a tank holding **3,000 m³**. Which one goes through?

`POST /tank/transfer` locks the tank rows in ID order, then checks the available fuel. The first request to acquire the locks succeeds. The second sees the updated balance and fails. A concurrency test verifies that exactly one transfer succeeds and the total stays at 3,000 m³.

[API routes](https://github.com/huuuuu777/information-system-oil-tanks/blob/main/server/app/routers/tanks.py) · [Transfer logic](https://github.com/huuuuu777/information-system-oil-tanks/blob/main/server/app/services/tank_service.py) · [Concurrency test](https://github.com/huuuuu777/information-system-oil-tanks/blob/main/server/tests/test_transfer_concurrency.py)
