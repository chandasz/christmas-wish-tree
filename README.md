# 🎄 Christmas Wish Tree

A Christmas wish website:

1. Create an account.
2. Decorate your own **3D Christmas tree** — drag to rotate it, add ornaments,
   lights, garland, a star, snow and gifts.
3. Save the tree and copy **your tree link**.
4. Send the link to your friends. They open it, spin your tree, choose an
   ornament colour, write a wish, and hang it on your tree. No account needed for them.
5. Wishes stay locked as a surprise and **open on 25 December**.

## ⚠️ Important: demo mode vs real sharing

GitHub Pages only hosts static files — it has no database. So:

- **Demo mode (default):** accounts and wishes are saved in the browser's
  `localStorage`. Everything works for testing on one device/browser, but a
  friend on another phone cannot really send you a wish.
- **Real sharing:** connect the free **Firebase** backend (5 minutes, steps
  below). Then accounts, trees and wishes are stored online and friends on any
  phone can hang wishes on your tree.

## Make real sharing work (free Firebase)

1. Go to <https://console.firebase.google.com> → **Add project** → name it
   e.g. `christmas-wish-tree`.
2. In the project: **Build → Authentication → Get started → Sign-in method →
   Email/Password → Enable**.
3. **Build → Firestore Database → Create database** → start in production mode.
4. **Project settings (⚙️) → Your apps → Web (`</>`)** → register the app →
   copy the `firebaseConfig` values.
5. Open `index.html`, find `FIREBASE_CONFIG` near the top of the script, and
   paste your values:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza...", authDomain: "christmas-wish-tree.firebaseapp.com",
     projectId: "christmas-wish-tree", storageBucket: "...",
     messagingSenderId: "...", appId: "..."
   };
   ```

6. In **Firestore → Rules**, paste these rules and publish:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /trees/{treeId} {
         allow read: if true;
         allow create: if request.auth != null;
         allow update: if request.auth != null
                       && request.auth.uid == resource.data.ownerUid;
         match /wishes/{wishId} {
           allow create: if true;
           allow read: if request.auth != null
                       && request.auth.uid ==
                          get(/databases/$(database)/documents/trees/$(treeId)).data.ownerUid;
         }
       }
     }
   }
   ```

   Note: the "open on 25 December" lock is in the website code. A technical
   friend could still peek early through the database, so treat it as a fun
   surprise lock, not strong security.

7. Also remove the **"Preview wishes now (testing only)"** button from
   `index.html` before sharing publicly, if you don't want anyone to peek.

## Test it on your computer

Just open `index.html` in a browser, or run a tiny local server:

```bash
cd christmas-wish-tree
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy free on GitHub Pages

1. Create a new **public** repository on GitHub, e.g. `christmas-wish-tree`
   (do not add a README there).
2. In this folder, run:

   ```bash
   git init
   git add .
   git commit -m "Christmas Wish Tree website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/christmas-wish-tree.git
   git push -u origin main
   ```

   Replace `YOUR-USERNAME` with your GitHub username.

3. On GitHub, open your repository → **Settings → Pages** →
   under **Build and deployment**, choose **Deploy from a branch**,
   branch **`main`**, folder **`/ (root)`** → **Save**.
4. After about a minute your site is live at:

   ```
   https://YOUR-USERNAME.github.io/christmas-wish-tree/
   ```

5. To update the site later:

   ```bash
   git add .
   git commit -m "Update Christmas Wish Tree"
   git push
   ```

Merry Christmas! 🎅🎄
