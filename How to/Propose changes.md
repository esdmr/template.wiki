# How to propose a change via pull request

- [1: Setting up](#1-setting-up)
- [2: Applying the changes](#2-applying-the-changes)
- [3: Testing the changes](#3-testing-the-changes)
- [4: Creating a Changeset](#4-creating-a-changeset)
- [5: Push the changes](#5-push-the-changes)

## 1: Setting up

1. If you do not have `write` permissions, fork the project.
2. Clone the (forked) repository if you have not already.
3. Create a new branch following [the naming convention](name-branches#for-pull-requests).
4. Optionally push the branch to upstream.
5. Install or update all dependencies: `pnpm install`.

## 2: Applying the changes

Do any modifications that is needed. Do not mix multiple changes together.

## 3: Testing the changes

1. Lint the project: `pnpm run lint`.
2. Build the project: `pnpm run build`.
3. Test the project: `pnpm run test`.

## 4: Creating a Changeset

Run `pnpm run changeset`.

## 5: Push the changes

1. Add all the changes: `git add .`.
2. Commit all the changes: `git commit`.
3. Push all the changes: `git push origin --set-upstream`.
4. Create a pull request.
