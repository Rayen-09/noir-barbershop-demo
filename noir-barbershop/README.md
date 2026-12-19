# NOIR Barbershop — portfolio demo

A responsive, bilingual (English/Arabic) single-page barbershop website. It includes:

- English / Arabic language toggle with RTL layout
- Responsive mobile navigation
- Services and sample JOD prices
- About and photo gallery sections
- Appointment request form that opens WhatsApp with a pre-filled message
- Demo-data label and comments showing what must be replaced

## Preview locally

1. Extract the ZIP file.
2. Open `index.html` in a modern browser. An internet connection is needed for the Google Fonts and Unsplash photos; the layout and text are stored locally.

## Before showing it to a real business

Edit `index.html` and replace all sample details:

1. Search for `WHATSAPP_NUMBER` near the bottom and enter the shop's WhatsApp number in international format, digits only. For a Jordanian mobile number, this is usually `9627XXXXXXXX`.
2. Replace the sample address (`Abdoun, Amman`), opening hours, prices, service names and business story with details approved by the owner.
3. Replace the photo URLs with photos the business owns or has permission to use. The current photos are remote Unsplash images and need an internet connection.
4. Change the page title and description near the top if you rename the business.
5. Remove the yellow `Portfolio demo · replace details` label only after all demo information is replaced and approved.

The booking form does not store information or confirm appointments. It opens WhatsApp and asks the visitor to send a message. The shop must reply to confirm the appointment.

## Publish free with GitHub Pages

1. Create or sign in to a GitHub account.
2. Create a **public** repository, for example `noir-barbershop-demo`.
3. Upload `index.html`, `README.md`, and the `assets` folder to the top level of the repository.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. After GitHub finishes deploying, open the URL shown in the Pages section. It will usually look like `https://YOUR-USERNAME.github.io/noir-barbershop-demo/`.

GitHub Pages sites are public. Do not upload private client details, login credentials, phone lists or other sensitive information. GitHub Pages hosts static websites; this demo does not include a private database or admin dashboard.

## Notes

- GitHub Pages is free for public repositories on GitHub Free. A custom domain is optional and costs extra.
- The website uses only HTML, CSS and browser JavaScript; it does not need a build step or paid hosting.
- This is a fictional portfolio concept. Do not present the sample address, operating hours, services, prices or business history as verified facts.
