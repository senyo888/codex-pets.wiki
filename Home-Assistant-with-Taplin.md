# Bring Codex Pets to Home Assistant with Taplin

[Taplin](https://senyo888.github.io/codex-pets/taplin/) is a Home Assistant AI companion.
[Try the interactive demo](https://senyo888.github.io/codex-pets/taplin/#demo)
with sample data. It never connects to your home.

[Illustrated tour](https://github.com/senyo888/taplin/blob/main/docs/tour.md) · [Source code](https://github.com/senyo888/taplin)

The [Taplin selection](https://senyo888.github.io/codex-pets/taplin/#pick) includes
three residents, seven visiting friends and one special guest.

- **Residents** — Bubble, Sprout and Ember
- **Visiting friends** — Bella, AetherWing, AetherCore, AetherMite, Aetherbite, Calian and Scarlet
- **Special guest** — Pocket Santa

For a desktop pet, choose **Open in Codex** on the pet’s installer page. You can skip Taplin.
To adopt in ChatGPT, [choose a pet](Adopt-in-ChatGPT) and confirm on its shared page. Your Taplin visitor stays the same.

## Install Taplin

Install the [latest stable Taplin release](https://github.com/senyo888/taplin/releases/latest) through Home Assistant’s built-in
Marketplace. You’ll need an administrator account and **Home Assistant 2026.12.2 or later**.
[Read the installation guide](https://github.com/senyo888/taplin/blob/main/docs/installation.md).

- **Marketplace update** — [Back up Home Assistant and your Taplin settings](https://github.com/senyo888/taplin/blob/main/docs/migration.md),
  then choose **Marketplace → Installed → Taplin → Update**. Reload each browser and app.
  Keep just one Taplin module managed by Marketplace.
- **Preview** — Keep it installed and [back it up before updating](https://github.com/senyo888/taplin/blob/main/docs/migration.md#backup-and-recovery-for-both-builds).
  Marketplace can’t reinstall the preview.
- **Manual installation** — [Keep your existing files](https://github.com/senyo888/taplin/blob/main/docs/migration.md#changing-installation-method).
  Skip the Marketplace steps to avoid loading Taplin twice.

### First installation

1. Open **Settings → Marketplace → Add from link**. Enter `https://github.com/senyo888/taplin`
   and choose **Add**. Connect GitHub through Home Assistant if prompted.
2. Open **Taplin** from **Browse**. If asked for the type, choose **Dashboard**.
3. Check that Marketplace offers the latest stable release. Skip commit IDs and pre-releases.
   Choose **Install**, review the warning and confirm. Then choose **Reload**.

If this is your first custom card and Taplin is missing after a reload,
[check the installed module](https://github.com/senyo888/taplin/blob/main/docs/troubleshooting.md#installation).
If the module still returns a 404 on a new server, an administrator may need to restart Home Assistant once.

### Choose where your pet appears

Open **Edit dashboard → Add card → Taplin**.

- **Floating pet** — Choose **Add Taplin to sidebar → Create sidebar entry**.
  Wait for **Taplin is ready**, cancel the unsaved card and choose **Done**.
  Open **Taplin → Start setup** in the sidebar to choose the view, person and pet.
- **Dashboard card** — Skip the sidebar step. Choose a pet, save the card
  and choose **Done**.

As an administrator, tap the paw on the welcome page or the light on the
saved card. Open **Quick start → Check installation** and allow up to a minute
for all five checks.

## Invite a friend

Follow the [illustrated invitation steps](https://github.com/senyo888/taplin/blob/main/docs/tour.md#invite-a-friend) on your dashboard.

1. Tap the paw or the light on the Taplin card.
2. Choose **Pet and movement** → **More pets** → **Codex Pets**.
3. Preview a friend. For a first visit, choose **Invite to stay**.
   If someone is already visiting, choose **Replace friend** or cancel to keep them.

Replacing a friend starts the new visit here. Other views that hosted the
previous visitor return to their regular pets.

Each browser or app remembers one visitor for each Home Assistant address
and account. Pocket Santa and friends invited from local files share that slot.
If you switch from your phone to a tablet, invite the friend
on the tablet too.

To end a visit, open **Pet and movement** → **Manage visit**. Choose
**Return to regular pet** on this view or **End visit** for all participating
views on the same account, browser or app and Home Assistant address.

## Bring your own files

1. Use your own compatible v2 package or choose a pet from the Taplin
   selection. **Use with Taplin** opens the guide for a supported pet.
2. Keep `pet.json` and `spritesheet.webp` from the same package together.
   If you’re using the guide, follow its files link and save both under
   **Manual download**. For example, here are
   [Bubble’s two files](https://senyo888.github.io/codex-pets/install/floaty/#files).
   **Bubble comes with Taplin.** You don’t need to download Bubble separately.
3. On the Taplin card, open **Pet and movement** → **More pets** →
   **Local files**. Select both files and check the preview.
4. Choose **Adopt pet on this browser** to keep the pet on this view or
   **Invite friend** for a visit. Confirm with **Invite to stay** or **Replace friend**.

## If a file opens in the browser

Use the browser’s save or download option. Check the names and make sure
both files came from the same pet. The website can’t change your dashboard.
You don’t need to enter a Home Assistant address or token on the site.

For artwork credits, choose **Read README** on the installer.
Keep the creator credit, source and [CC BY 4.0 licence](https://github.com/senyo888/codex-pets/blob/main/LICENSE)
when sharing a pet, and describe any changes.

## Request a Taplin Special Guest appearance

1. Use [Add Your Pet](https://github.com/senyo888/codex-pets/issues/new?template=add-your-pet.yml)
   to open a GitHub issue for an idea, artwork or a finished package. If you
   have files ready, attach them or share a public link under **Artwork or package**.
2. In **Taplin Special Guest request**, suggest an occasion or describe what
   happens when someone answers the door. [See an example](https://senyo888.github.io/codex-pets/taplin/#special-guest).

If you’ve already submitted your pet, add the request to the original issue.
For a listed pet without a usable issue, [search Codex Pets issues](https://github.com/senyo888/codex-pets/issues)
first. If there’s no request yet, open one issue titled
**Taplin Special Guest request — [pet name]** and include the catalogue link.
If you use the pet form, choose **A pet already in the catalogue** and paste
the link under **Artwork or package**. Only confirm declarations that apply
to you. You don’t need to upload the files again.

GitHub issues are public. Leave out private links, Home Assistant details and
personal information. Taplin chooses guests separately from catalogue review.
A listing doesn’t guarantee an appearance or a date.

---

## Explore our other projects

<p align="center">
  <a href="https://senyo888.github.io/humidity-intelligence/"><img src="https://raw.githubusercontent.com/senyo888/taplin/main/docs/assets/project-humidity-intelligence.svg" alt="Humidity Intelligence →" width="268"></a>
  <a href="https://senyo888.github.io/thermal-intelligence/"><img src="https://raw.githubusercontent.com/senyo888/taplin/main/docs/assets/project-thermal-intelligence.svg" alt="Thermal Intelligence →" width="268"></a>
</p>
