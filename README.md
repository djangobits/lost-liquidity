# Lost Liquidity

Find and withdraw what you forgot in Tezos DeFi: liquidity pools, farms, lending markets, vaults and ovens, including those whose website is long gone.

Everything is in one file, `tezos-liquidity.html`. It has no server of its own and runs in your browser.

## Use it

Open **https://djangobits.github.io/lost-liquidity/**. This website is served by GitHub Pages directly from this repository, so it runs the code you see here ([how to verify](#verify-this-page)).

Or run it from your own computer:

1. Download `tezos-liquidity.html` and open it in your browser.
2. Connect your wallet, or look up an address without connecting.
3. Withdraw positions one by one, or select several and confirm them together.

Wallets that scan a QR code (AirGap, Kukai, Temple on the phone) work with the file opened directly. The Temple browser extension only connects to pages with a web address:

```
python3 -m http.server 8765 --bind 127.0.0.1
```

Run this in the folder with the file, then open http://127.0.0.1:8765/tezos-liquidity.html.

## What it covers

QuipuSwap, Plenty, SpicySwap, Vortex, Alien's Exchange, FlameDEX, Dexter, Sirius, youves, Kolibri, ctez, wXTZ, Checker, TezFin, Yupana, Kord.Fi, Crunchy, Matter, Wrap, SalsaDAO, Dogami, Lyzi, Smartlink, Tezos Domains, akaSwap, objkt.com, fxhash, Versum, Kalamint, Tezotopia and more. It also finds the separate accounts that delegating needed until 2019. The full list is on the page.

The list of pools and farms is from 2026-12-31. Pools created later are not in it.

## Good to know

- Every withdrawal is checked with a dry run before your wallet opens. Your wallet signs, and nothing moves without your confirmation.
- The page reads public chain data from TzKT and public Tezos nodes, and loads the Beacon SDK from jsDelivr (fixed version, checksum verified) when you connect a wallet.
- Some contracts are paused, broken or out of funds, so not everything it finds can be withdrawn.
- Values are estimates. Use it at your own risk, and check every operation in your wallet before you sign.

## Verify this page

The website at https://djangobits.github.io/lost-liquidity/ is served by GitHub Pages directly from the `main` branch of this repository. To check that both have the same code, compare the checksums.

Mac and Linux:

```
curl -s https://djangobits.github.io/lost-liquidity/tezos-liquidity.html | shasum -a 256
curl -s https://raw.githubusercontent.com/djangobits/lost-liquidity/main/tezos-liquidity.html | shasum -a 256
```

Windows (PowerShell):

```
curl.exe -s -o website.html https://djangobits.github.io/lost-liquidity/tezos-liquidity.html
curl.exe -s -o repository.html https://raw.githubusercontent.com/djangobits/lost-liquidity/main/tezos-liquidity.html
Get-FileHash website.html, repository.html
```

Both checksums should be the same. Right after an update they can differ for a few minutes.

This covers the copy you just downloaded, not later visits, and it does not say whether the code is safe. For the most certainty, download the file from a specific commit, review it, and open that copy.

## Fonts

Bricolage Grotesque and Instrument Sans are embedded under the SIL Open Font License. The license texts are in `fonts/`.
