# ODK

ODK (Open Data Kit) is an open-source toolkit that helps organisations collect, manage, and use data, particularly in areas with limited internet connectivity. It enables users to create custom data collection forms on mobile devices and collect data offline. ODK Collect is the client-side app, and ODK Central is the server-side app.

To learn more about ODK, click [here](https://docs.getodk.org/).

OpenG2P uses the ODK Collect App to collect and manage registrant information. The app works offline, allowing field registrations in areas without internet connectivity. The details are uploaded to ODK Central when the agent has internet access.

The app also has an integrated QR code scanning application to scan the ID card of the registrant. The scanning application automatically populates the KYC data of the registrant in the ODK form and verifies the digital signature to establish the card's authenticity.<br>

### Feature and functionality

<table><thead><tr><th width="283">Feature</th><th>Functionality</th></tr></thead><tbody><tr><td><strong>Offline Data Collection</strong></td><td>ODK Collect allows users to collect data offline, which is crucial for field registrations in areas without internet connectivity.</td></tr><tr><td><strong>Custom Forms</strong></td><td>Users can create custom data collection forms tailored to their specific needs, enhancing the flexibility and adaptability of the platform.</td></tr><tr><td><strong>Integration with ODK Central</strong></td><td>The data collected using ODK Collect is stored and managed on ODK Central and allows organizations to access and analyze the data easily, even if it was collected offline.</td></tr><tr><td><strong>QR Code Scanning</strong></td><td>QR code scanning in ODK Collect allows users to quickly capture information from ID cards or other sources by scanning QR codes.</td></tr><tr><td><strong>Digital Signature Verification</strong></td><td>ODK Collect verifies the digital signature of scanned ID cards, ensuring the authenticity of the information provided.</td></tr><tr><td><strong>Language Support</strong></td><td></td></tr><tr><td><strong>Calendar</strong></td><td></td></tr><tr><td><strong>Capture the Location Details</strong></td><td></td></tr></tbody></table>

## Registration process

The three steps involved in the registration process using the ODK Collect App are:

* ODK Central Configuration
* Field Registration
* Bringing the data into the registry

### ODK Central Configuration

A program administrator/manager performs the configuration. The program administrator/manager must perform these necessary configurations to enable the field registration agent to collect information on the ODK Collect App.

* Create ODK form in ODK Central - To learn the steps, click [here](user-guides/create-a-form.md).
* Provide ODK form access to the field registration agent - To learn the steps, click [here](user-guides/provide-form-access-to-field-agent.md).

### Field registration

The field registration agent downloads the ODK form using the ODK Collect App. To learn the steps, click [here](user-guides/download-form-on-odk-collect.md).

After downloading the app, the agent visits the field and follows these steps for registration:

* Captures the registrant's consent and records it.
* Scans the ID card of the registrant to populate his/her KYC data.
* Record further information such as household size, income, and home size.
* Submits the registrant's information.

The submitted forms are uploaded to ODK Central once the agent moves to an area with internet connectivity.

### Bringing the data into the registry

The registry reads submitted forms from ODK Central in one of two ways:

* **Registrations and updates to records** come in through the [Connector](../../platform/platform-services/connector/functional-specifications.md#odk-central-as-a-source), and go through the registry's approval.
* **Activities**, such as visits or sowings, are [pulled into an activity register](../../products/registry/registry/features/activity-register.md#pulling-activities-from-odk-central).

For the wider picture, see [Offline Capabilities](../../products/registry/registry/features/offline-capabilities.md).

## ODK language support

## ODK geographic

## Demo video

{% embed url="https://youtu.be/0jjkq4SoONM" %}

## Related user guides

:notebook\_with\_decorative\_cover:[Create ODK Form](user-guides/create-a-form.md)

:notebook\_with\_decorative\_cover:[Provide ODK Form Access to Field Agent](user-guides/provide-form-access-to-field-agent.md)

:notebook\_with\_decorative\_cover:[Download Form on ODK Collect](user-guides/download-form-on-odk-collect.md)
