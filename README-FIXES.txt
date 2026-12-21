StudyPlus Uganda — student login update

What changed:
- Added a dedicated Student Login panel on the Login page.
- Student login uses the student's registered Firebase email + password.
- Student login verifies that users/{uid} exists and has role=student.
- Blocked student accounts are rejected.
- Generic login remains for institutions and the owner (Grant).
- Auth-state handling now reports missing profiles instead of silently treating them as students.
- Hello You statuses and call history now use Firestore instead of local-only browser storage.
- Contact lookup accepts common local/international phone formats and registered student email.
- Storage rules now limit chat file/voice-note access to members of the relevant chat.
- Firestore rules add owner-controlled, user-owned status access.

Deploy:
1. Extract this ZIP.
2. Rename StudyPlus-Uganda-Firebase.html to index.html.
3. Upload the site files to Netlify (not Firebase).
4. If updating Storage rules, paste storage.rules into Firebase Storage Rules and publish.
5. If you want the new shared status feature, publish the included firestore.rules in Firebase Firestore Rules. This replaces the current rules file, so review it against any rules you have changed since our last session before publishing. The files do not change Firebase console settings automatically.

Student account requirement:
A student must first register using the Student Sign Up form. Firebase Authentication creates the email/password account and Firestore users/{uid} stores role=student. Existing users created only in Firestore, without a Firebase Authentication account, cannot sign in until an Auth account is created for them.

Important test plan:
- Register a new student with a unique email and password (6+ characters).
- Log out, then use Student Login with those same credentials.
- Register a second student on another device/browser to test messaging and calls.
- Test calls on HTTPS and grant microphone/camera permissions. STUN-only calling may fail across some networks; production reliability requires TURN.

Group chat works, but group voice/video calling is not implemented in this package; one-to-one voice/video calling is implemented using WebRTC. Calls may need a TURN server for reliable connections across mobile networks. This package is a code update, not a live deployment or a guarantee that every Firebase feature works before testing against your project's published rules and indexes.
