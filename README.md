# Attendance check-in: setup guide

Kids scan a QR code, tap their name, confirm, done. Management sees a live dashboard. The database refuses bad entries, so there is no cleaning step. Cost: $0.

## What is in this folder

| File | What it is |
|---|---|
| `schema.sql` | The database: tables, rules, functions and your 50 names |
| `checkin.html` | What the kids see after scanning the QR code |
| `coach.html` | Coach page: opens the session, shows the QR code, live roll call |
| `dashboard.html` | Management dashboard (login required) |
| `config.js` | Your Supabase URL and key (you fill this in) |
| `common.js`, `style.css`, `vendor/` | Shared code and libraries (no internet libraries needed) |

## Setup (about 45 minutes)

### 1. Create the Supabase project
1. Go to supabase.com, create a new project and **choose the Singapore region**.
2. Keep your database password somewhere safe. You won't need it for this app.

### 2. Run the schema
1. Open `schema.sql` in a text editor.
2. Near the bottom, find the commented block "7. Staff logins". Remove the `--` marks and put in your real emails. Use role `manager` for people who may see the dashboard, and `coach` for coaches. A manager can also open sessions.
3. In Supabase, open **SQL Editor > New query**, paste the whole file and press **Run**. You should see "Success". It is safe to run again.

### 3. Connect the pages
1. In Supabase open **Project Settings > API**. Copy the **Project URL** and the **anon public** key.
2. Put them in `config.js`. Never use the `service_role` key.

### 4. Publish the pages (free)
Pick one:
- **GitHub Pages:** create a repository, upload all files in this folder (keep the `vendor` folder), then Settings > Pages > deploy from the main branch.
- **Vercel:** drag the folder into a new project, or import the repository. No build settings are needed.

Your pages will be at `https://<your-site>/checkin.html`, `/coach.html` and `/dashboard.html`.

### 5. Allow the login links
In Supabase open **Authentication > URL Configuration**. Set **Site URL** to your site address and add the same address under **Redirect URLs** (for example `https://<your-site>/**`). Without this, login emails send people to the wrong place.

### 6. Try it
1. Open `coach.html`, enter your email, tap the link in the email, then press **Open today's session**.
2. Scan the QR code with a phone and check in.
3. Open `dashboard.html` and check the numbers.

## How a training day works
1. Coach opens `coach.html` and presses **Open today's session**. Tuesday and Friday are pre-set to 7 to 9pm. On Sunday, set the start and end time.
2. Kids scan, tap their name, tap "Yes, that's me". They see a green screen and it resets for the next kid.
3. The coach watches the live list. Use the dropdown to fix a mistake, mark someone Excused or Late, or press **Mark all remaining present** for the little ones.
4. Public holiday or competition? Press **Cancel session**. It won't count against anyone.

Check-in opens 30 minutes before the start and closes 30 minutes after the end. Anyone arriving more than 15 minutes after the start is recorded as Late.

## What the database enforces
- Names come from the roster, so nobody types a name.
- One check-in per player per session, with no duplicates possible.
- Check-in only works with the live QR code and only inside the time window.
- Nobody outside the staff list can read attendance. Kids' phones can only call "get roster" and "check in".

## Managing players
In Supabase open **Table Editor > players**.
- **New kid:** add a row with the display name. They appear on the next scan.
- **Kid has left:** untick `active`. Their history stays in the reports.
- **Joined date:** `joined_on` makes sure a new kid isn't marked absent for sessions before they arrived.

## Things to check in your roster
- I treated **Isaiah Chin** and **Hong Guan** as duplicates because each appeared twice, so there are 50 names, not 52. If they are two different kids, rename one of each pair and add the second.
- Look-alike names that kids could mis-tap: Erviz and Erzan (Subianto), Boon Zen Juan and Boon Zen Yu, Ooi Pinn Haow and Ooi Jaye Haow, Aidan Lee and Aidan Yeo, Jacob Ng and Jacob Koh, Elgin Lim and Eidan Lim. The confirm step catches most mistakes. You can edit the display names to be clearer.
- I title-cased names (for example LONG YAOZHONG BJORN became Long Yaozhong Bjorn). Edit any that came out wrong.

## Limits to know about
- **Tap-a-name can be faked.** A kid could tap a friend's name. The coach's live list is how you catch this. If it becomes a problem, we add a per-kid PIN.
- **Free plan pause:** Supabase pauses free projects after a week of inactivity, which is possible over a long school break. Open the Supabase dashboard once a week to keep it awake, or restore it from the dashboard if it pauses. The Pro plan ($25 a month) never pauses.
- **Login emails:** Supabase's built-in email sender has a small hourly limit. That is fine for a handful of staff. If staff get stuck, ask them to wait a few minutes and try again.
- **Kids' data:** the roster uses names only, with no photos or contact details. The QR code is the only way to see the roster. Check what PDPA requires for minors, such as parental consent, with your club.
- **Session counts:** a session only exists once a coach opens it. If nobody opens it, there is no record for that day and it doesn't count.
