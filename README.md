# Your furniture shop website: setup guide

This folder is your whole website. Once it's set up, you manage it from a private admin page at **yoursite.netlify.app/admin**. There you can upload furniture photos, add or remove products, change prices and update your shop details, with no code.

Everything here is free. It takes about 20–30 minutes the first time.

## What's in the folder

| File / folder | What it is |
|---|---|
| `index.html` | The shop website |
| `content/products.json` | Your products (edited for you by the admin page) |
| `content/settings.json` | Shop name, phone, WhatsApp, currency, delivery fees, hours |
| `images/uploads/` | Where your uploaded photos are kept |
| `admin/` | The admin page (Decap CMS, free and open source) |
| `netlify.toml` | Hosting settings |

---

## Step 1: Create a free GitHub account

GitHub stores your website's files and keeps a history of every change.

1. Go to **github.com/signup** and create an account. Choose your username carefully, because you'll need it in Step 3.
2. Confirm your email address.

## Step 2: Put the website files on GitHub

1. Unzip `mrfurniture-site.zip` on your computer.
2. On GitHub, click the **+** at the top right, then **New repository**.
3. Set **Repository name** to `mrfurniture-site`. Leave it **Public** and tick **Add a README file**. Click **Create repository**.
4. In the new repository, click **Add file → Upload files**.
5. Open the unzipped `mrfurniture-site` folder on your computer and select **everything inside it**: `index.html`, `README.md`, `netlify.toml` and the `admin`, `content` and `images` folders. Drag it all onto the GitHub page. Use Chrome or Edge, since they keep the folders intact.
6. Click **Commit changes** at the bottom.

You should now see the `admin`, `content` and `images` folders listed in your repository.

## Step 3: Tell the admin page where your files are

1. In your repository, open the `admin` folder, then `config.yml`.
2. Click the **pencil icon** (Edit) at the top right of the file.
3. On line 5, change `YOUR-GITHUB-USERNAME` to your actual GitHub username. For example, if your username is `amina-furniture`, the line becomes:
   `repo: amina-furniture/mrfurniture-site`
4. Click **Commit changes…** and then **Commit changes** again.

## Step 4: Publish the website on Netlify (free hosting)

1. Go to **app.netlify.com/signup** and choose **Sign up with GitHub**. Allow access when asked.
2. Click **Add new project → Import an existing project → GitHub**.
3. Choose the `mrfurniture-site` repository.
4. Leave **Build command** empty and set **Publish directory** to `.` (a single dot). Click **Deploy**.
5. After about a minute your site is live at an address like `random-name-123.netlify.app`.
6. Optional: to get a nicer name, go to **Project configuration → Change project name**, for example `amina-furniture.netlify.app`.

Write down your site address. You need it in the next step.

## Step 5: Let the admin page log in with GitHub

This is a one-time security setup. It makes sure only you can edit the shop.

**On GitHub:**
1. Go to **github.com/settings/developers**, click **OAuth Apps**, then **New OAuth App**.
2. Fill in:
   - **Application name:** `Shop admin`
   - **Homepage URL:** your site address, e.g. `https://amina-furniture.netlify.app`
   - **Authorization callback URL:** `https://api.netlify.com/auth/done`
3. Click **Register application**.
4. Copy the **Client ID** and keep it somewhere safe.
5. Click **Generate a new client secret** and copy it too. GitHub shows it only once.

**On Netlify:**
1. Open your project, then go to **Project configuration → Security → OAuth** (on some screens it's called **Access & security → OAuth**).
2. Under **Authentication providers**, click **Install provider**.
3. Choose **GitHub**, paste the Client ID and Client Secret, and click **Install**.

## Step 6: Start managing your shop

1. Go to `https://your-site.netlify.app/admin`.
2. Click **Login with GitHub** and approve.
3. Open **Shop details** and enter your real shop name, WhatsApp number (with country code, digits only, e.g. `256700123456`), phone, address, currency and delivery fees. Click **Publish → Publish now**.
4. Open **Products**. For each product, upload a **Main photo**, fix the name and price, and add your own finishes. Delete the sample products you don't need with the trash icon. Click **Publish** when you're done.
5. Wait about a minute, then refresh your site to see the changes.

---

## Test on your computer (optional)

You can run the site and the admin page on your own computer before it goes online. Nothing you do there uses Netlify credits.

**A. View the site.** You need Python, which is free: on Windows install it from the Microsoft Store or python.org (tick "Add to PATH"); a Mac already has it.
1. Open a terminal in the unzipped `mrfurniture-site` folder. On Windows, open the folder, click the address bar, type `cmd` and press Enter. On a Mac, right-click the folder and choose **New Terminal at Folder**.
2. Run: `python -m http.server 8000` (on a Mac: `python3 -m http.server 8000`)
3. Open **http://localhost:8000** in your browser. Press Ctrl+C in the terminal to stop.

(Double-clicking `index.html` also opens the site, but it only shows the built-in sample products and no uploaded photos. Use the steps above to see your real content.)

**B. Try the admin page too.** You also need Node.js, which is free from nodejs.org (choose the LTS version).
1. Keep the first terminal running. Open a **second** terminal in the same folder and run: `npx decap-server`
2. Open **http://localhost:8000/admin**. It opens straight away with no login, and your edits and photo uploads save directly into the folder on your computer.
3. Refresh http://localhost:8000 to see the changes.

To put your local changes online, upload the changed files (`content/` and any new photos in `images/uploads/`) to GitHub with **Add file → Upload files**. Or keep doing all your editing at the online `/admin` page instead.

## Everyday tips

- **Do all your changes, then press Publish once.** The free Netlify plan gives 300 credits a month, and each publish uses 15. That's about 20 publishes a month, which is plenty if you batch your edits. Uploading photos alone doesn't use credits, because they go live with your next publish.
- **Keep photos small.** Visitors loading big photos also uses credits. Before uploading, shrink each photo to about 1600 pixels wide and under 500 KB. The free site **squoosh.app** does this in seconds.
- **Photos per finish:** in a product's *Finishes* list, you can add a photo of the piece in each colour or fabric. The site switches to that photo when a customer picks it.
- **Product order:** drag products up or down in the list to change the order of the "Featured" sort.
- **Sold out:** untick *Available to order* to show a "Sold out" badge without deleting the product.
- **Your own domain** (e.g. `www.yourshop.com`): buy one from any domain seller, then add it in Netlify under **Domain management**. HTTPS is included free.
- **Letting staff edit:** they need their own GitHub account. Add them in your repository under **Settings → Collaborators**.

## If something goes wrong

- **"Not Found" or a login error on /admin:** check that the username in `admin/config.yml` matches yours exactly (Step 3), and that the callback URL in your GitHub OAuth app is exactly `https://api.netlify.com/auth/done`.
- **Changes don't show:** wait a minute, then refresh the page with Ctrl+F5, or pull down to refresh on a phone. In Netlify, the **Deploys** tab shows whether the last publish finished.
- **Made a mistake?** Every change is saved in GitHub's history. In Netlify's **Deploys** tab you can click an older deploy and choose **Publish deploy** to roll back.
Development environment successfully configured.
Testing Netlify branch deployment.