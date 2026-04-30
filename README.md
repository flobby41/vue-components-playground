# Vue 3 Composition API — Learning Playground

This project was built to learn Vue 3 Composition API coming from a React background. Each component is implemented as the Vue equivalent of a common React pattern.

## Components

### `FilterableList.vue`

- **Vue concepts**: `ref`, `computed`
- **React equivalent**: `useState` + `useMemo`
- **What it does**: real-time filtering of a list with a search input

### `ContactForm.vue`

- **Vue concepts**: `reactive`, `computed`, watch-like blur validation
- **React equivalent**: `useState` + controlled inputs + inline validation
- **What it does**: contact form with per-field validation on blur and success state on submit

## How to run

```sh
npm install && npm run dev
```
