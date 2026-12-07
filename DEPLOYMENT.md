# Create a new GitHub repository and deploy with Vercel

This bundle is already arranged as a repository root. After extracting the ZIP, the folder should contain `public/`, `vercel.json`, `server.js`, `package.json`, and these Markdown files together.

## 1. Create the GitHub repository

Create a new repository under the correct Billypod account. For the cleanest first upload, leave **Add a README**, `.gitignore`, and license unchecked; this bundle already includes its own files.

## 2. Add the project files

Recommended for a whole folder: use GitHub Desktop. In GitHub Desktop, clone the new empty repository to your computer, copy the **contents** of the extracted `billypod-student-innovation` folder into that cloned repository folder (not one folder level deeper), review the changed files, commit to `main`, then choose **Push origin**.

If using GitHub's website, extract the ZIP first; GitHub does not unpack ZIPs into a website. Upload files and folders while preserving their hierarchy. The first-level `public` folder and root `vercel.json` must be at the repository root. Do not place `vercel.json` inside `public`, and do not create `public/public`.

Correct structure:

```text
repository-root/
├── public/
│   ├── index.html
│   ├── app.js
│   ├── styles.css
│   ├── manus-routes.json
│   ├── images/
│   └── media/
├── vercel.json
├── package.json
├── server.js
├── README.md
├── DEPLOYMENT.md
└── CONTENT-STATUS.md
```

After upload, check the path in GitHub's breadcrumb: `public/index.html` must be inside the `public` folder. `vercel.json` must be beside `public`, at repository root. Commit the changes.

## 3. Import it in Vercel

In Vercel, choose **Add New → Project**, import the new repository, select Root Directory `./`, and Framework Preset `Other`. If an Output Directory field is shown, set it to `public`. No dependencies, build step, or environment variables are needed for the static site. Deploy.

The supplied root `vercel.json` rewrites page paths to the app shell so routes such as `/projects` and `/media` can be opened directly. After deployment, verify the homepage and those routes from the Vercel-provided domain.

## Note about addresses

Vercel assigns a `*.vercel.app` address. A short project/domain name such as `billypod.vercel.app` is only available if Vercel permits that name and it has not already been claimed. The new repository name and Vercel project name can be chosen to be short, but a new repository is not required just to change a domain on an existing project.
