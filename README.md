# Peoples Gas (Pennsylvania) for Home Assistant

Imports your Peoples Natural Gas usage and bill cost into the Energy dashboard, with sensors for the Price to Compare, commodity rate, last bill and balance.

**Unofficial.** Not affiliated with the utilities or the PA PUC. See the
[source repository](https://github.com/pkmnct/pa-power-notifier) for how it works, the full setup guide and issues.

## Install

With [HACS](https://hacs.xyz): HACS → ⋮ → Custom repositories → add this repository's URL
as an **Integration**, then install **Peoples Gas (Pennsylvania)** and restart Home Assistant.

Manually: copy `custom_components/peoples_gas/` into your Home Assistant `config/custom_components/`
and restart.

Then Settings → Devices & services → Add integration → **Peoples Gas (Pennsylvania)**.

Setup guide: [https://github.com/pkmnct/pa-power-notifier/blob/main/docs/home-assistant.md#peoples-gas](https://github.com/pkmnct/pa-power-notifier/blob/main/docs/home-assistant.md#peoples-gas)

Requires Home Assistant 2026.2.0 or newer. Version 0.1.1.

This repository is generated from [pa-power-notifier](https://github.com/pkmnct/pa-power-notifier); please open
issues and pull requests there.
