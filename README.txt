SMARTCLASSROOM LK - COMPLETE LMS MVP
====================================
This is a working starter MVP, not a finished production school platform.

FEATURES IN THIS VERSION
- Email/password student registration and login (Supabase Auth)
- Sinhala/English interface labels
- Grade 1-13 student profile selection
- Published learning materials (PDF links, past papers, videos)
- Published MCQ quizzes
- Automatic quiz marking via a secure database function
- Student score history
- Admin-only material and quiz creation
- Admin student list (limited to 100 records in this starter)

FILES
- index.html: web application
- schema.sql: Supabase database, security policies and secure quiz scoring
- README.txt: setup instructions

STEP 1 - GITHUB
1. Download and extract this ZIP.
2. Sign in at https://github.com.
3. Create a repository named smartclassroom-lk.
4. Upload index.html, schema.sql and README.txt into the repository root.
5. Commit the upload.

STEP 2 - SUPABASE
1. A parent/guardian should help create/manage the project and review privacy settings.
2. Create a project at https://supabase.com.
3. Open SQL Editor, paste all of schema.sql, and run it.
4. In Project Settings > API (or API Keys), copy the Project URL and anon/publishable key.
5. In index.html, replace the empty SUPABASE_URL and SUPABASE_ANON_KEY values.
6. Commit the updated index.html to GitHub.
7. In Authentication > URL Configuration, add your deployed Cloudflare Pages URL as the Site URL and an allowed redirect URL.
8. For student accounts, configure email confirmation as appropriate. Students must use an email they can access.

STEP 3 - CLOUDFLARE PAGES
1. Sign in to https://dash.cloudflare.com.
2. Open Workers & Pages > Create application > Pages > Connect to Git.
3. Connect GitHub and select smartclassroom-lk.
4. Framework preset: None.
5. Build command: leave blank.
6. Build output directory: / (if rejected, use .).
7. Deploy and use the provided *.pages.dev URL.

STEP 4 - GIVE ADMIN ACCESS
For safety, the first admin role must be assigned by a trusted project owner in Supabase Auth user management using trusted app_metadata, not by editing the public website.
Set app_metadata role to admin for the intended admin user. Sign out and sign back in so the new token claims apply.
Do not share your admin login. Never give admin access to students.

STEP 5 - ADD MATERIALS
In the Admin tab, add title, grade, subject and URL.
For public Google Drive PDFs: share only that specific PDF with "Anyone with the link" as Viewer, if it is intended for public distribution. Copy its share link into Resource URL.
For videos, use a YouTube watch URL.
Only upload/share materials you have permission to distribute.

STEP 6 - CREATE QUIZZES
In Admin > Create MCQ quiz, add a JSON array. Example:
[
  {
    "question_en": "What is 2 + 2?",
    "question_si": "2 + 2 කීයද?",
    "choices_en": ["1", "2", "4", "5"],
    "choices_si": ["1", "2", "4", "5"],
    "correct": 2
  }
]
The correct index starts at zero: 0=first choice, 1=second, 2=third, 3=fourth.
The public question view does not expose correct answers. Quiz scores are calculated and saved by the secure SQL function.

SECURITY / PRIVACY
- Never place the Supabase service_role key, secret keys, passwords or private credentials in index.html or GitHub.
- The anon/publishable key is intended for public clients only when Row Level Security is correctly configured.
- Do not publish student emails, names, grades, scores or private records.
- Ask a parent/guardian to help with accounts, data privacy, and any collection of student information.
- Do not collect unnecessary student information. Consider guardian consent and applicable school/local privacy requirements.
- The initial admin policy relies on trusted Supabase app_metadata. Do not let users set their own admin role.
- Before public launch, have a knowledgeable adult review the security setup and test with non-sensitive test accounts.

LIMITATIONS / NEXT DEVELOPMENT
This MVP does not yet include password reset UI, teacher role, class enrolment approval, file uploads, lesson completion tracking, assignment submissions, certificates, moderation, analytics or a dedicated mobile app. These can be added in later stages.
Free hosting/database plans have quotas and may change. There is no guarantee of unlimited concurrent students. Test capacity with a small group before inviting a large audience.
