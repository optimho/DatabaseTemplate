# ProtectionDeviceDataBase — Technical Specification

## 1. Overview

A web application for managing instrumentation devices The system stores device metadata, KKS location codes, maintenance records on a manitenance card.
An example of a maintenance card looks like this:
![alt text](<Cal card-1.jpg>)

Tag number is the tag associated with the transmitter and should be a KKS number.
Alt Tag number can be used for a short number if and abreviated number is used for the device but not a requirement.

System should be a KKS derived system name. Point should be what it does and should de called point description. Function should be a dropdown list of {indication, trip, sis, control}
range should be the range of the transmitter and should be made up of a number and a quantity like {Bar, degrees C, t/hr, and so on} drawings should contain one or more drawings or p&IDs for the instrument in question. Resource consents should contain zero or more numbers. calibration notes should consist of a memo that one can use to add notes on how to calibrate the device.
there should be a link to manual that can be uploaded t the database, but it must be compressed and saved in a folder. Location should be a note about where the devices is located. a place for a small picture to be uploaded.

Then Loops is the section of the calibration card that is filled in during calibration.

now this is an example of the old database card for creating a new point.
"C:\Users\micha\claudeProject\InstrumentDatabase\make point.jpg"

We will use out KKS scheme like we did in the ProtectionDatabase application
That will replace the Station, system, tag.
Criticality is {A,B,C, SIS, SCE}
KPI is {Yes or No} bool
PECPR is a {Yes or no} bool
Resource Consent can be a number of consent numbers
Accuracy limits is a percentage {1% of range, 5% of range, 1% of reading, 5% of Reading}

The Device data will be type {Level, pressure, temperature}
The device data should also include Manufacture, the part number, range, the unit of measurement {Bar, Bar Gauge, degrees C, and more please complete } the setting should be a magnitude followed by a unit of measurement {please give all the unit of measurements}
drawing number, this could be more than one, please add manual this too could be more than one.
Stores number is a field that is linked to our store.
Please add serial number.
A place that you can upload a setting file will be good, again the file needs to be saved in the folder
Notes is a box that can have any specifics in like testing info, cautions and so on.
Analogue Data
includes a unit of Measurement {drop down wih units}
Ideal outputs can be {0-10mA, 4-20mA,1-5v, and a number of standard instrumentation loop quantities }
The card should also have a number of loops like {Transmitter, HMI, GAUGE, .. }

Digital Lable a name of the digital

This is filled in and will be copied across to the cal card.

you will use the same system that we used for the protectiondatabase in the dashboard we can drill down into station / system and so on and open up the device once in the device you will be able to maintain a loop you will be able to select what loop you are testing as you will notice on the calibration card of old"C:\Users\micha\claudeProject\InstrumentDatabase\Cal card.jpg" that a device can have more than one loop.
There needs to be a field to store the name of the person doing the test.
The equipment numbers and calibration date of the test equipment could be more than one.

The database needs to be able to be backed up along with all its documents that get saved.
The database needs to be able to be restored.

Multi-user with email/password authentication and role-based access control (user / admin).

Deployed on a Raspberry Pi and exposed over Tailscale Funnel.

---

## 2. Tech Stack

| Layer        | Choice                                        |
| ------------ | --------------------------------------------- |
| Framework    | Next.js 15 (App Router)                       |
| Runtime      | Bun                                           |
| Language     | TypeScript                                    |
| Styling      | TailwindCSS v4 + @tailwindcss/postcss         |
| Database     | SQLite via bun:sqlite (no ORM, raw SQL)       |
| Auth         | better-auth (email/password, session cookies) |
| File storage | Compressed gzip files in `public/uploads/`    |
| Deployment   | Raspberry Pi + Tailscale Funnel               |

> **Note:** The server must be started with `bun --bun run dev/start`. Without `--bun`, `bun:sqlite` is not available server-side.

---

## 3. KKS Code Structure

KKS (Kraftwerk-Kennzeichensystem) is the international power station identification system used to uniquely locate every piece of plant equipment. All KKS parts are entered by the user when creating a device. The assembled string is stored as a UNIQUE indexed column — no two devices can share the same KKS.

Is it possible expanding on this KKS Structue to include a prepopulated dropdown list with descriptions to help select a system, the same for standard equipment codes, and component codes.

| Field               | Level   | Example | Format              |
| ------------------- | ------- | ------- | ------------------- |
| Station             | Prefix  | THI     | 3 uppercase letters |
| Unit                | Level 0 | 1       | 1 digit             |
| System Code         | Level 1 | BBA     | 3 uppercase letters |
| System Number       | Level 1 | 01      | 2 digits            |
| Equipment Unit Code | Level 2 | AP      | 2 uppercase letters |
| Equipment Number    | Level 2 | 001     | 3 digits            |
| Component Code      | Level 3 | EY      | 2 uppercase letters |
| Component Number    | Level 3 | 01      | 2 digits            |

**Assembly rule:** `{station}{unit}{system_code}{system_number}{equipment_unit_code}{equipment_number}-{component_code}{component_number}`

**Example:** `THI1BBA01AP001-EY01`

The `kks_full` column is UNIQUE — no two devices can share the same KKS.

---

## 4. Database Schema

### Auth tables (managed by better-auth)

`user`, `session`, `account`, `verification` — created automatically by better-auth on first run. The `user` table has an additional `role TEXT NOT NULL DEFAULT 'user'` column (values: `'user'` or `'admin'`).

---
