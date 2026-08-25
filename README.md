# TCP Appointment Web Manager

A browser-based appointment manager implemented without a web framework. A custom TCP server speaks HTTP/1.1 directly, routes GET and POST requests through a controller, renders responsive HTML, and stores appointments in a local text file. Users can add, edit, delete, search, and view appointments.

## Requirements

- .NET 8 SDK
- TCP port 8080 available
- A modern web browser

## Setup and run

```bash
dotnet restore
dotnet run
```

Open `http://127.0.0.1:8080`. The included sample record can be edited or removed through the interface. Changes are saved to `appointments.txt`.

## Project structure

- `Program.cs` — application entry point and dependency wiring.
- `HttpServer.cs` — raw HTTP request parsing and response writing over TCP.
- `AppointmentController.cs` — request routing, validation, and CRUD actions.
- `AppointmentDatabase.cs` — thread-safe file persistence and search.
- `Appointment.cs` — appointment model and serialization.
- `HtmlView.cs` — HTML pages, forms, cards, and styles.
- `appointments.txt` — sample persistent data.
- `Prac4.csproj` — .NET 8 project configuration.

## Category

Web Development — HTTP and MVC Fundamentals
