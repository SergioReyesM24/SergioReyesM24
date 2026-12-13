[← Back to my profile](https://github.com/SergioReyesM24)

![AgendaGo · AI appointment booking · Master’s project](assets/agendago.png)

[Visit AgendaGo](https://agendagoweb.vercel.app/) · **My role** · Full-stack development, voice integration and cloud deployment

I built AgendaGo as part of my final project for a master’s degree in generative AI engineering. I wanted people to be able to book by phone while staff continued to manage their day in a calendar.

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
    A[Phone call via Twilio] --> B[Voice assistant]
    B --> C[Check staff shifts and appointments]
    C --> D{Time available?}
    D -->|No| E[Offer alternatives]
    E --> F[Caller chooses a time]
    D -->|Yes| F
    F --> G[Submit booking to the API]
    G -->|Success| H[Confirm to caller]
    G -->|Success| I[Appointment in staff calendar]
```

## What I built

| Layer | Responsibility |
| --- | --- |
| React and TypeScript | Staff can create, edit and filter appointments by date, employee or customer. |
| Twilio and generative AI | The voice assistant turns a spoken request into a service and a preferred time, then calls booking tools. |
| Python, FastAPI and SQLAlchemy | The API checks availability, searches for alternatives and stores appointments. I documented the API with OpenAPI. |
| Access and deployment | I implemented JWT authentication and role-based permissions for multiple businesses. I deployed the containerized backend on Google Cloud Run behind API Gateway and the frontend on Vercel. |

## What I took away

The most useful design decision was separating what the caller meant from what the business could actually offer. The assistant can interpret “Friday afternoon.” The scheduling code needs a specific service, working hours and an available employee. Keeping those decisions separate also gave me a way to investigate a bad suggestion one step at a time.

The source repositories are private. This public overview uses an illustrative conversation and contains no customer records.
