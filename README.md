# Rental driver check (ID reader .NET)

Matches the driver at handover to the booking photo. This is the ID reader .NET version, written in C#.

Quick selfie at the desk, one match call, and the keys get released or held.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

I tested this on a couple of devices only. Your results may differ.
