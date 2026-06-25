# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This is a static HTML/CSS workshop site for a Git/GitHub hands-on practice session (Git/GitHub復習会). Participants each add a self-introduction card to `index.html` as a way to practice the full Git/GitHub workflow: clone → branch → edit → commit → push → pull request → merge.

There are no build tools, package managers, compilers, or test frameworks. The site runs directly by opening `index.html` in a browser.

## Architecture

Three files only:

- `index.html` — the self-introduction card page. All participant cards live in the `.cards` section, below the `<!-- 参加者のカードはこの下に追加 -->` comment.
- `style.css` — card grid layout and individual card styles. Cards are flex-wrapped 280px-wide white panels with a hover lift effect.
- `README.md` — the Japanese-language workshop manual explaining the full Git workflow steps for participants.

## Card Structure

Each participant card follows this exact HTML structure:

```html
<div class="card">
    <div class="card-icon">🎉</div>
    <h2>名前</h2>
    <p class="role">肩書き</p>
    <p class="message">自己紹介メッセージ</p>
    <div class="likes">
        <span>好きなもの：</span>○○、△△、□□
    </div>
</div>
```

New cards are inserted directly before the closing `</section>` tag, below the existing participant cards.

## Branch Convention

Feature branches use the pattern `feature/<name>-card` (e.g. `feature/tanaka-card`). The `main` branch is the integration branch where all cards are merged via pull request.
