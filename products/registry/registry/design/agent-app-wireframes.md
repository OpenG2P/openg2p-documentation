---
description: Prototype screenshots of the OpenG2P agent mobile app.
---

# Agent app wireframes

These screenshots are navigation mocks. They are not the built app, and they do not call IAM, Keycloak, or registry APIs. Back to [Agent App](agent-app.md).

The latest clickable prototype is the clean UI. A later pass added offline record download and change-request screens. Earlier wireframes show a mock Keycloak login, BFF loading, and waiting PBMS and G2P Bridge screens.

The folder `Wireframe - rendered` holds the earlier prototype source (`index.html`, `app.js`, `styles.css`). It has no screenshot files. The images below come from the copied media folders.

Prototype screens differ from the decided design in a few places. The clean login screen collects a username and password in the app. The design opens a system browser or Custom Tab. Home in the agri mock lists Farmer, Crop, Livestock, Land, and Agents as peer tiles. For one Farmer Registry, the registers are Farmer and Household. Land and Livestock are Farmer sections.

## Latest prototype

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-login.png" alt="Prototype login"><figcaption><p>Login. The prototype collects credentials in the app. Staff sign-in can be tried from this screen.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-staff-refused.png" alt="Staff login refused"><figcaption><p>Staff login refused. The app is for field agents only.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-home.png" alt="Home with connected systems"><figcaption><p>Home. Connected systems first, with form, draft, and record counts. Payments and Delivery show as coming later.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-phone-home.png" alt="Phone Home layout"><figcaption><p>Phone layout of Home.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-more-menu.png" alt="Home More menu"><figcaption><p>More menu on Home, with agent, deployment, offline simulation, and sign out.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-farmer-hub.png" alt="Farmer hub functions"><figcaption><p>Farmer hub. Forms, drafts, records, program submit, and National ID.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-forms.png" alt="Farmer forms list"><figcaption><p>Farmer forms list. Each row opens a form.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-form-filled.png" alt="Farmer registration form"><figcaption><p>Farmer registration form filled in the prototype. The real app hosts the section renderer SDK.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-drafts.png" alt="Drafts list"><figcaption><p>Drafts waiting to be finished.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-offline-saved.png" alt="Form saved offline"><figcaption><p>Form saved offline. The prototype says the draft is kept on the phone until sync.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-sync.png" alt="Sync screen"><figcaption><p>Sync. Nothing waiting after a successful upload in the prototype.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-payments-waiting.png" alt="Payments coming later"><figcaption><p>Payments hub. Payments and mark paid are not available yet.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-limited-hub.png" alt="Limited agent Farmer hub"><figcaption><p>Limited agent. Records and National ID are shown without access.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-clean-limited-denied.png" alt="Records access denied"><figcaption><p>Records opened without permission. The prototype shows that access is denied.</p></figcaption></figure>

## Offline records and change requests

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-list.png" alt="Farmer records list"><figcaption><p>Farmer records. Download all, download this page, or save one record for offline use.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-download-one.png" alt="One record downloaded"><figcaption><p>One record saved on the phone.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-download-page.png" alt="One page downloaded"><figcaption><p>One page of records downloaded.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-download-all.png" alt="Whole list downloaded"><figcaption><p>The whole record list downloaded.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-offline-all.png" alt="Offline records after full download"><figcaption><p>Offline. Only downloaded records can be opened.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-offline-one.png" alt="Offline with one saved record"><figcaption><p>Offline after saving one record. Only that record is listed.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-offline-cr.png" alt="Offline change request form"><figcaption><p>Change request created offline against a cached record.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-offline-cr-saved.png" alt="Change request saved offline"><figcaption><p>Change request saved offline until sync.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-records-cr-uploaded.png" alt="Change request uploaded"><figcaption><p>Change request uploaded and sent for staff review.</p></figcaption></figure>

## Earlier wireframe

<figure><img src="../../../../.gitbook/assets/agent-app-wf-sketch-keycloak.png" alt="Mock Keycloak agent login"><figcaption><p>Earlier wireframe. Mock Keycloak agent-realm login in a browser.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-sketch-bff-loading.png" alt="Loading connected systems from BFF"><figcaption><p>Earlier wireframe. Home loading connected systems from a mock BFF.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-sketch-social-home.png" alt="Social registry Home"><figcaption><p>Earlier wireframe. Social registry Home with Household connected and PBMS waiting.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-sketch-pbms-waiting.png" alt="Disbursement list waiting"><figcaption><p>Earlier wireframe. Disbursement list waiting on a PBMS agent API.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/agent-app-wf-sketch-bridge-waiting.png" alt="Proof of delivery waiting"><figcaption><p>Earlier wireframe. Proof of delivery waiting on an agency API. Capture stays disabled.</p></figcaption></figure>
