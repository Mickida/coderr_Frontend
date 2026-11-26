# Coderr Frontend

![Coderr Logo](assets/logo/logo_coderr.svg)

Frontend for Coderr, a freelancer marketplace. Built with Vanilla
JavaScript (no framework) and provided by the Developer Akademie.

- **Live demo:** https://coderr.daniel-micklausch.de
- **Backend:** [coderr_Backend](https://github.com/Mickida/coderr_Backend), hosted at https://mickida.pythonanywhere.com

Guest logins are available on the login page.

## Run locally

1. Start the [Coderr backend](https://github.com/Mickida/coderr_Backend) at `http://127.0.0.1:8000`.
2. Open this folder in Visual Studio Code.
3. Right-click `index.html` and choose **Open with Live Server**.

The frontend picks the backend automatically (`shared/scripts/config.js`):
on `localhost` / `127.0.0.1` it uses the local backend, otherwise the
hosted one.

## JSDoc

The generated documentation lives in `scripts/docs/`. Open
`scripts/docs/index.html` in the browser.

## License

Developed as part of the Developer Akademie GmbH advanced training program.
(„Entwickelt im Rahmen des Weiterbildungsprogramms der Developer Akademie GmbH.")

The frontend is provided by the Developer Akademie GmbH and licensed under the
„Developer Akademie Lernlizenz (Nicht-kommerziell)", see [LICENSE.md](LICENSE.md).
It is published here for non-commercial portfolio purposes only.
