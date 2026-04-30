## Overview

CommunityApp is a command-line community management tool. It lets residents post announcements, create events, and sign up for scheduled activities — all from an interactive terminal menu.

---

## Running the Application

```bash
cd CommunityApp
dotnet run
```

> Requires .NET 10 or later.

---

## Login

When the application starts you are presented with a **Login** screen. Use the arrow keys to select your name from the list, then press **Enter**.

- If no users exist yet, two default accounts are created automatically:
  - `Admin` (Admin role)
  - `Resident` (Resident role)

---

## Main Menu

After logging in you will see:
- An **upcoming event reminder** banner (if you have any attended events starting within the next 7 days)
- The **latest announcement** (if any)
- The main menu

```
<Your Name> (<Role>) — What would you like to do?
  > Create Announcement
    View Announcements
    Add Event
    View Events
    Logout
    Exit
```

Navigate with the **arrow keys** and confirm with **Enter**.

| Option              | Description                                   |
|---------------------|-----------------------------------------------|
| Create Announcement | Post a community announcement                 |
| View Announcements  | Browse announcements, optionally by category  |
| Add Event           | Schedule a new community event                |
| View Events         | Browse and interact with upcoming events      |
| Logout              | Return to the login screen                    |
| Exit                | Close the application                         |

---

## Creating an Announcement

1. Select **Create Announcement** from the main menu.
2. Enter a **title** (required).
3. Enter a **body** (required).
4. Select an **announcement type**:
   - `Normal` — a standard community post
   - `LostAndFound` — lost or found items in the community
   - `ForSale` — items a resident wants to sell
   - `Maintenance` — planned maintenance or service outages
   - `Community` — general community news
   - `AdminAlert` — urgent alert displayed in red (**Admin / Manager only**)
5. Confirm with **Y** to post, or **N** to cancel.

The most recent announcement is always shown at the top of the main menu, color-coded by type.

---

## Viewing Announcements

1. Select **View Announcements** from the main menu.
2. Choose a **filter**: `All`, `Normal`, `Admin Alert`, `Lost & Found`, `For Sale`, `Maintenance`, `Community`, or `← Back`.
3. Announcements are shown newest-first, each in a color-coded panel with its timestamp and type.

---

## Adding an Event

1. Select **Add Event** from the main menu.
2. Fill in the prompted fields:
   - **Title** (required)
   - **Description** (required)
   - **Event type** — `Standard` or `GroupActivity`
   - **Location** (required)
   - **Start date/time** — format `yyyy-MM-dd HH:mm` (e.g. `2026-06-15 14:00`)
   - **End date/time** — must be after start
3. If the time overlaps an existing event, you will see a warning and can choose to continue or cancel.
4. **GroupActivity only:** Choose a time slot length (30 or 60 minutes). For each generated slot, set the maximum number of participants.
5. Confirm with **Y** to save.

---

## Viewing Events

1. Select **View Events** from the main menu.
2. A list of upcoming events is shown sorted by start date. Events you are already attending are marked **(Attending)**.
3. Select an event to see its details:
   - Title, description, date/time, location, type, and creator.
   - **GroupActivity** events show available time slots. Press **Space** to toggle your selection on each slot, then **Enter** to confirm.
4. After viewing details, you can save the event to your personal calendar by confirming the prompt.
5. Select **← Back** to return to the list without making changes.

---

## Roles

| Role     | Create Announcements        | Set AdminAlert | Add Events | View Events |
|----------|-----------------------------|----------------|------------|-------------|
| Resident | Yes (all except AdminAlert) | No             | Yes        | Yes         |
| Manager  | Yes                         | Yes            | Yes        | Yes         |
| Admin    | Yes                         | Yes            | Yes        | Yes         |

---

## Data Storage

Your data is stored locally in the `Data/` folder inside the application directory:

| File                      | Contents                            |
|---------------------------|-------------------------------------|
| `Data/residents.json`     | User accounts and calendar entries  |
| `Data/events.json`        | Community events                    |
| `Data/announcements.json` | Posted announcements                |

These files are created automatically on first use and can be backed up or reset by copying/deleting them manually.