
### **Instructions:**

1.  **Save the Code:** Copy the entire content below and save it in a file named `report.md`.
2.  **Save the Images:** Save all the screenshots you provided in the **same directory** as the `report.md` file.
3.  **Rename the Images:** Rename the images sequentially in the order they appear in the report: `1.png`, `2.png`, `3.png`, and so on.

---

```markdown
# CTF Write-up: Credential Harvesting via Phishing

**Objective:** The goal of this challenge was to perform a social engineering attack to capture user credentials. This was achieved by cloning a legitimate website, hosting it on a server accessible from the internet, and masking the URL to trick a victim into entering their login details.

## Tools Used

*   **Social-Engineer Toolkit (SET):** For creating the credential harvesting attack and cloning the website.
*   **localxpose:** A tunneling service to expose the local phishing server to the internet.
*   **Facad1ng:** A Python tool for masking URLs to make them appear more legitimate.
*   **Zphisher:** An alternative all-in-one phishing tool.

---

## Step-by-Step Walkthrough

### Step 1: Initializing the Social-Engineer Toolkit (SET)

The attack began by launching the Social-Engineer Toolkit. The attacker's local IP address (`192.168.1.12`) was confirmed, which is essential for setting up the listener. From the main menu, **`2) Website Attack Vectors`** was chosen.

![Step 1: SET Main Menu](1.png)

### Step 2: Selecting the Attack Method

Within the Website Attack Vectors menu, **`3) Credential Harvester Attack Method`** was selected to create a phishing page designed to capture form submissions (like usernames and passwords). To create a realistic phishing page, **`2) Site Cloner`** was chosen as the technique.

![Step 2: Selecting Credential Harvester](2.png)

### Step 3: Cloning the Target Website

SET was configured to use the attacker's IP (`192.168.1.12`) as the POST back address. The target URL `https://intranet.fisat.ac.in/` was provided for cloning. SET then successfully cloned the site and started a web server on port 80.

![Step 3a: Cloning the website](3.png)

The cloned website was verified by accessing it locally in a browser at `http://192.168.1.12`.

![Step 3b: Viewing the cloned site locally](4.png)

### Step 4: Exposing the Local Server with `localxpose`

To make the local phishing site accessible to victims on the internet, a tunneling service was required. The `localxpose` client was downloaded and installed.

![Step 4a: Downloading localxpose](5.png)

The `.deb` package was installed using `dpkg`.

![Step 4b: Installing localxpose](6.png)

The first step after installation is to log in to the `localxpose` account.

![Step 4c: localxpose login instructions](7.png)

### Step 5: Authenticating and Creating a Tunnel

An access token was copied from the `localxpose` dashboard.

![Step 5a: Copying access token](8.png)

This token was used to log in via the command line, successfully authenticating the client.

![Step 5b: Authenticating with the token](9.png)

A tunnel was then created to forward traffic from a public URL to our local server on port 80.

![Step 5c: Tunnel created successfully](10.png)

### Step 6: Preparing the URL Masking Tool (`Facad1ng`)

To make the phishing URL more convincing, a URL masking tool called `Facad1ng` was cloned from GitHub.

![Step 6a: Facad1ng GitHub Repository](11.png)

An initial attempt to run the tool failed due to missing Python dependencies.

![Step 6b: Installing dependencies](12.png)

The dependencies were successfully installed using `pip3 install -r requirements.txt --break-system-packages`.

![Step 6c: Dependencies installed](13.png)

### Step 7: Creating a Stable Tunnel via the Web UI

For a more reliable URL, a new tunnel was created using the `localxpose` web dashboard.

![Step 7a: Creating new tunnel](14.png)

The tunnel was configured to forward HTTP traffic to `localhost:80`.

![Step 7b: Configuring the tunnel](15.png)

A new, stable public URL was generated: `http://lwdctqwstv.eu.loclx.io`.

![Step 7c: New tunnel active](16.png)

This new URL was tested and confirmed to be serving the cloned FISAT login page.

![Step 7d: Testing the new public URL](17.png)

### Step 8: Masking the Final URL

The `Facad1ng` tool was used to mask the new `localxpose` URL. It generated several convincing-looking links that incorporated the original domain name, making them much more likely to deceive a victim.

![Step 8: Masked URL generated](18.png)

### Step 9: The Attack - Capturing Credentials

The victim accesses the phishing link, which appears to be the legitimate site.

![Step 9a: Victim views the phishing page](19.png)

The victim enters their credentials (in this case, `hacker` / `hacker`).

![Step 9b: Victim enters credentials](20.png)

After submission, the connection to the local server might fail, but it's too late for the victim.

![Step 9c: Post-submission error page](21.png)

### Step 10: Success! Credentials Harvested

The SET terminal shows a "HIT!" and prints the captured credentials sent via the POST request.

**`POSSIBLE USERNAME FIELD FOUND: userid=hacker`**
**`POSSIBLE PASSWORD FIELD FOUND: password=hacker`**

![Step 10: Credentials captured in SET](22.png)

## Alternate Method: Zphisher

A similar result was achieved using `Zphisher`, another popular and automated phishing tool.

![Alternate Method 1: Zphisher GitHub](23.png)

Zphisher also successfully captured the victim's IP address and the same login credentials.

![Alternate Method 2: Credentials captured in Zphisher](24.png)

---

## Conclusion

The challenge was successfully completed. By combining website cloning (SET), network tunneling (`localxpose`), and URL obfuscation (`Facad1ng`), we were able to create a convincing phishing attack and harvest the target credentials.
```