# Privacy Policy for TabNap for Microsoft Edge

**Effective Date:** July 13, 2026  
**Developer/Publisher:** Past2New Labs  

At Past2New Labs, we believe your browser utility should work for you without compromising your privacy. This Privacy Policy explicitly outlines how the **TabNap for Microsoft Edge** extension ("TabNap", "we", "our", or "the extension") handles data, permissions, and user information.

---

## 1. Core Commitment: Zero External Data Collection
TabNap operates **100% locally on your device**. We do not collect, store, harvest, transmit, monetize, or sell any personal data, browsing history, web traffic, or identifiable user information to external servers, third parties, or analytics platforms. No account creation, sign-in, cloud synchronization, or external server communication is required for the extension to function.

---

## 2. How We Use Browser Permissions
To provide its core memory-saving and resource-monitoring features, TabNap requests specific Microsoft Edge browser permissions. All data accessed via these permissions remains strictly isolated on your local machine:

* **`tabs` & `tabGroups`:** Used exclusively to query open browser tabs, display their titles and URLs inside the local TabNap side panel interface, and execute local tab pausing (`discard`) and resuming (`reload`) commands.
* **`storage` (Local Storage):** Used to save your customized extension preferences (such as Auto Sleep timers and toggle settings) and to store your aggregated historical resource savings (RAM freed and estimated data saved). This data is stored locally via `chrome.storage.local` and never leaves your device.
* **`sidePanel`:** Used strictly to render TabNap's interactive management dashboard within the browser's native side panel.
* **`webRequest` & Host Permissions (`<all_urls>`):** Used strictly to read HTTP response headers (specifically `content-length`) on completed network requests to calculate real-time data bandwidth usage per tab. **We never inspect, record, log, or transmit webpage content, URLs visited, request bodies, or personal browsing history.**
* **`alarms`:** Used to schedule lightweight background timers that check for inactive tabs eligible for Auto Sleep without running continuous background scripts.

---

## 3. Third-Party Links & Financial Transactions (PayPal)
TabNap contains an optional "Support / Buy Me a Coffee" button within the extension interface. 
* Clicking this button redirects you to an external, secure third-party payment website (**PayPal.me**). Clicking this optional button opens the official PayPal website in a new browser tab. The donation is entirely voluntary and is processed solely by PayPal. TabNap never receives or stores your payment credentials or financial information.
* TabNap does not process, intercept, or store any financial details, credit card numbers, payment credentials, or transaction histories. All voluntary tips or financial transactions are handled entirely by PayPal under their own respective terms of service and privacy policies.

---

## 4. Remote Code & Tracking Cookies
* **No Remote Code:** TabNap is self-contained. It does not evaluate, fetch, or execute any external JavaScript, WebAssembly, or remote code.
* **No Tracking:** TabNap does not use cookies, web beacons, tracking pixels, or third-party analytical telemetry (such as Google Analytics).

---

## 5. Data Retention & User Control
Because all preferences and statistical usage analytics are stored locally on your device, you retain absolute control over your data:
* **Deletion:** You can permanently delete all stored TabNap data at any time by uninstalling the extension from Microsoft Edge or by clearing your browser's local extension data.

---

## 6. Children's Privacy
TabNap is a general-utility productivity tool that does not knowingly collect any personal information from children or adults of any age.

---

## 7. Changes to This Policy
We may update this Privacy Policy periodically to reflect changes in our practices, browser API requirements, or legal standards. Any updates will be reflected by modifying the "Effective Date" at the top of this document.

---

## 8. Contact Information
If you have any questions, concerns, or inquiries regarding this Privacy Policy or how TabNap operates, please contact us at:  
**Email:** past2new.dev@gmail.com  
**GitHub:** https://github.com/past2new/tabnap
