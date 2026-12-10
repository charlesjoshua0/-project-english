# CampusLink

English class project: a social app that helps university students who come from all parts of the country meet people with similar interests and feel welcome on campus.

> "CampusLink" is a temporary name. To change it, edit the title in `index.html` and `const APP = "CampusLink";` in its script.

## Files

| File | What it is |
|---|---|
| `index.html` | Interactive prototype of the app. Open it in any browser (double click). It works offline and uses demo data only. |
| `PITCH.md` | Presentation script for 4 people (Shark Tank style), with what to show in the demo for each part. |

## Screens in the prototype

1. **Login** with a university email (any email ending in `@unal.edu.co` works in the demo).
2. **Real-time map** with live activities and color filters (social, academic, sports, culture).
3. **Activity details**: schedule, organizer, and registration as attendee or collaborator.
4. **Route module**: path on the map, walking time and steps.
5. **Group chat** for each activity, with simulated replies.
6. **Notifications** based on the interests in your profile.
7. **Photo gallery**, where you can upload a photo from your computer.
8. **Profile**: role, hobbies and interests.
9. **AI assistant** that answers simple questions about campus life (example answers, not a real AI).

Navigation: a bottom bar (Map, Activities, Chats, Gallery, Profile), plus Notifications 🔔 and AI 🤖 buttons at the top and a Back button.

## Run with Docker

```bash
docker compose up -d --build   # open http://localhost:8080
docker compose down            # stop it
```

After you change `index.html`, run the first command again to see the changes.
