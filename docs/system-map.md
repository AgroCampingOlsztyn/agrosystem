# AgroCamping system map

An arrow shows the direction of a call or a write.

The map has 37 components in five diagrams. A component that works in more than one area appears in more than one diagram.

## Guests, bookings and the reception panel

![A guest reaches the campsite through the website, Campcation, e-mail or WhatsApp. The website calls the Booking API with its MySQL database. Staff use the panel; its gateway calls the reception backend, which writes to SQLite and calls the Booking API, Gmail and the NBP rate service.](diagrams/map-bookings.svg)

## Mail, messages and daily jobs

![Mail sync, WhatsApp sync, arrival notifications, the weekly digest and the weather job use the reception database. The two sync jobs connect to Gmail and WhatsApp Business; arrival notifications and the weekly digest go out through ntfy.](diagrams/map-messages.svg)

## Operation and monitoring

![Arrows lead from the agro CLI to runit, from runit to the backend and the gateway, from Gatus, the certificate job and the alerts to the gateway, from the alerts to ntfy, and from maintenance to the database backups.](diagrams/map-operations.svg)

## Grant finder

![The grant finder reads announcement sources, asks the local llama-server or an optional hosted provider and writes to an SQLite FTS5 database. The reception backend reads the same database.](diagrams/map-grants.svg)

## Repositories, CI and deployment

![Arrows lead from GitHub and the operations repository to GitLab, from GitLab to the Gitea mirror, the knowledge base, the website, the Booking API and the GitLab Runner, from the runner to the reception backend, and from the asset library to the website.](diagrams/map-repositories.svg)

Diagram sources: [diagrams](diagrams), written in [D2](https://d2lang.com).
