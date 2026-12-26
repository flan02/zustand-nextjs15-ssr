# zustand-nextjs15-ssr

Testing how zustand works using nextjs15 server side

## Installation

```bash
npm install zustand
```

## Nextjs 16 ssr / cache components

```tsx
import { createStore } from 'zustand/vanilla'

export type UIState = {
  isDomiOpen: boolean
  selectedPack: string | null
  toggleDomi: () => void
  setSelectedPack: (pack: string | null) => void
}

export const createUIStore = (init?: Partial<UIState>) =>
  createStore<UIState>()((set) => ({
    isDomiOpen: false,
    selectedPack: null,
    ...init,
    toggleDomi: () => set((s) => ({ isDomiOpen: !s.isDomiOpen })),
    setSelectedPack: (pack) => set({ selectedPack: pack }),
  }))
  ```
  