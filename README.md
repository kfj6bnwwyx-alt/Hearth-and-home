# Hearth

Design source for **Hearth**, a calm, minimalist iOS app for controlling a smart home. It is built primarily around Home Assistant, with bridges to Google Nest, Apple HomeKit, Matter, and other networks as needed.

The design lives in a single [Pencil](https://pencil.dev) file, `home-automation.pen`. Open it with the Pencil app or the Pencil MCP server to view and edit the screens.

## What's inside

A full product design, not just a few screens:

- **Components**: status bar, floating tab bar, scene card, control tile.
- **Core screens**: onboarding / connect, home dashboard, room detail, device control (light), scenes, automations, connections (Home Assistant + Nest + HomeKit + Matter + more), customize dashboard, settings, household.
- **States**: first run, loading skeleton, empty dashboard, offline, connection failed, device unavailable, read-only / guest access, sign-out confirmation, undo toast, scene-activated celebration.
- **Themes**: full dark and light variants driven from one token set.
- **App icon** plus an edge-case / overflow reference board.

## Design system

- **Color**: amber accent ("hearth glow") as the single active color, tinted neutrals everywhere else, green reserved for secure, red for destructive. A separate deeper amber (`accent-text`) keeps links and icons legible on light surfaces.
- **Type**: one family (Geist), hierarchy through weight and scale.
- **Signature**: a warm hearth glow, used in exactly two earned moments (behind the home greeting and on scene activation), designed to respond to time of day.

## Editing

Pencil `.pen` files are encrypted. Do not edit them by hand; use Pencil tooling.
