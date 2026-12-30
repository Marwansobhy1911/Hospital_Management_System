# Hospital Management System

A C++/CLI and Windows Forms desktop app for booking appointments, surgery and laboratory tests. Patients can compare hospitals by rating, available beds or price. Administrators can add and remove hospitals and review patient reservations.

This [team coursework project](https://github.com/YoussefS14/Hospital_Management_System) uses local text files to simulate a database. I worked on the administrator interface and role-based access.

## Run the Windows demo

1. Open [SP_Project.sln](SP_Project.sln) in Visual Studio on Windows. The [project](GUI_SP/GUI_SP.vcxproj) targets .NET Framework 4.7.2 and the v143 toolset. Install C++/CLI support for that toolset if needed.
2. Set `GUI_SP` as the startup project. Run it with the working directory set to the [GUI_SP](GUI_SP) folder so the relative paths `Data/Hospitalinfo.txt` and `Data/UserInfo.txt` resolve.
3. Sign in with the fictional patient account `DemoPatient` and password `DemoOnly123`. The bundled record starts with no reservations.
4. Pick a hospital, make a reservation and check the booking list. Cancel the reservation to see the list change.

**Demo data only.** The application saves changes in plain text. Use fictional records and keep a copy of the original [Data folder](GUI_SP/Data) if you want to reset the walkthrough.

## Follow a booking through the code

| Question | Where to look |
| --- | --- |
| What happens when a user selects an action? | [Main form](GUI_SP/mainPage.h) and [event handlers](GUI_SP/mainPage.cpp) |
| Where are bookings made, cancelled and saved? | [mainFun.h](GUI_SP/mainFun.h) contains `makeReservation`, `cancelreservation` and the `SaveData` overloads. |
| How are hospitals, users and reservations represented? | [Structs.h](GUI_SP/Structs.h) |
| Where does the administrator manage records? | [Add a hospital](GUI_SP/Addpage.h), [list hospitals](GUI_SP/ListOfHopsital.h) and [list patients](GUI_SP/ListOfPatient.h) |

The booking flow uses each hospital’s fees, surgery price and length of stay to calculate costs. Patients can also filter hospital listings and review their laboratory reservations.
