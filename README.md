# Password Generator 🔐

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/Password-Generator)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


A React app that generates random passwords as you change the settings, with one-click copy to the clipboard.

**Live demo:** [password-generator-phi-jet.vercel.app](https://password-generator-phi-jet.vercel.app/)

## Features

- **Adjustable length** with a slider from 8 to 20 characters.
- **Include numbers** (`0–9`).
- **Include special characters** (`@#$%&(){}`).
- **Live regeneration.** A new password is generated as soon as you change any option.
- **Copy** to the clipboard in one click.

## React concepts used

- `useState` for the length, options and password
- `useCallback` to memoise the generator and copy functions
- `useEffect` to regenerate when the options change
- `useRef` to select the password field before copying

## Tech stack

- React 18
- Vite 6
- Tailwind CSS 3

## Run locally

```bash
git clone https://github.com/tirthchoksi72/Password-Generator.git
cd Password-Generator
npm install
npm run dev
```

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview the build |
| `npm run lint` | Run ESLint |

> This uses `Math.random()`, which is fine for learning. For truly secure passwords, use `crypto.getRandomValues()`.
