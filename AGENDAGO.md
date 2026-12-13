[← Back to my profile](https://github.com/SergioReyesM24)

![AgendaGo · 24/7 AI booking by phone and WhatsApp](assets/agendago.png)

[Visit AgendaGo](https://agendagoweb.vercel.app/) · **My role** · Full-stack development, phone and WhatsApp integration and cloud deployment

It’s 10 p.m. and the salon is closed. A customer sends a WhatsApp message asking for a haircut tomorrow afternoon. They can find out which times are available and book one right away. They can also call and ask the same question by voice.

I built AgendaGo as part of my master’s final project in generative AI engineering. The goal was to let businesses take bookings around the clock while keeping control of their schedules.

## Each business defines what’s available

A restaurant might offer lunch and dinner reservations, a salon might offer cuts and colour treatments, and a dental practice might offer check-ups and cleanings. A free slot for one service may be too short for another.

Businesses define their services and working hours. AgendaGo is designed to work with a custom calendar or connect to a business’s existing calendar. On both phone and WhatsApp, the assistant checks availability in real time against the requested service, staff shifts and existing bookings.

## What happens when the requested time is taken?

Imagine a customer calling a barbershop. This example illustrates the flow with fictional times.

> **Caller** — Could I get a haircut on Friday at five?
>
> **Assistant** — Five is booked. I can offer 4:30 or 5:30. Which works better?
>
> **Caller** — Let’s go with 5:30.

That last sentence expresses a preference. The booking still has to succeed. I designed the assistant to wait for the booking tool’s result before telling the caller that the appointment is confirmed.

```mermaid
flowchart TD
    A[Phone call] --> B[AI assistant]
    W[WhatsApp message] --> B
    B --> C[Check live availability for the service]
    C --> D{Time available?}
    D -->|No| E[Offer alternatives]
    E --> F[Caller chooses a time]
    D -->|Yes| F
    F --> G[Submit booking to the API]
    G -->|Success| H[Confirm by phone or WhatsApp]
    G -->|Success| I[Appointment in staff calendar]
```

## What I built

| Layer | Responsibility |
| --- | --- |
| React and TypeScript | Staff can create, edit and filter appointments by date, employee or customer. |
| Twilio and generative AI | The assistant turns a call or WhatsApp message into a service and a preferred time, then calls booking tools. |
| Python, FastAPI and SQLAlchemy | The API checks availability, searches for alternatives and stores appointments. I documented the API with OpenAPI. |
| Access and deployment | I implemented JWT authentication and role-based permissions for multiple businesses. I deployed the containerized backend on Google Cloud Run behind API Gateway and the frontend on Vercel. |

## What I took away

The most useful design decision was separating what the caller meant from what the business could actually offer. The assistant can interpret “Friday afternoon.” The scheduling code needs a specific service, working hours and an available employee. Keeping those decisions separate also gave me a way to investigate a bad suggestion one step at a time.

The source repositories are private. This public overview uses an illustrative conversation and contains no customer records.
