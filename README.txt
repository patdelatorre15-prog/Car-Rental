ROVE CAR & MOTO RENTAL — STANDALONE DEMO

CONTENTS
- index.html: complete static website, styling, rental calculator, add-ons, and reservation flow
- images/: original unbranded vehicle images

LOCAL TEST
Open index.html in Chrome or Edge. Select a vehicle, choose dates and pickup location, toggle add-ons, and submit the demo reservation.

GITHUB + CLOUDFLARE PAGES
1. Create a GitHub repository, such as rove-car-moto-rental-demo.
2. Upload index.html, README.txt, and the images folder to the repository root.
3. In Cloudflare, open Workers & Pages and create a Pages application connected to the repository.
4. Framework preset: None.
5. Build command: leave blank.
6. Output/root directory: /.
7. Deploy.

DIRECT CLOUDFLARE UPLOAD
Extract the ZIP and upload the complete rove-car-moto-standalone folder through Cloudflare Pages' Upload assets option.

IMPORTANT
This is a front-end demo. It calculates a sample rental estimate and displays a confirmation, but it does not reserve inventory, verify licenses, save inquiries, or collect payments. Connect it to the client's rental calendar, email/form service, CRM, and payment provider before commercial use.
