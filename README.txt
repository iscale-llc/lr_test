DNI TEST LANDER — theLeadRouter call tracking e2e
==================================================

WHAT THIS IS
  A single-file landing page (index.html) wired to campaign 3093
  "Dev - FEX Call DNI Test" on the QI tenant. It displays the primary
  tracking number +1 (619) 330-5765 in four places (header tel: link,
  CTA button, plain text, footer). The embedded snippet should swap
  all of them to the pool number +1 (619) 330-5768 on load.

HOSTING
  Any static host on any domain — no build step, no server code.
  CORS is open (*) on the impression endpoint, so cross-domain works.
  Just make sure it's served over http(s), not opened as a file:// URL
  (localStorage + fetch behave differently on file://).

TEST STEPS
  1. Host and open the page. Optionally add UTM params to test tag
     capture, e.g.  ?utm_source=dnitest&utm_campaign=e2e
  2. Watch the dark "DNI Debug" panel bottom-right:
       snippet loaded    yes
       impression POST   OK 200
       active number     +16193305768
       number swapped    YES -> pool
     If "number swapped" stays "no (primary shown)", the pool missed —
     report what the panel shows.
  3. Dial the number DISPLAYED ON THE PAGE within 30 minutes of loading
     (impression TTL). It should bridge to (619) 846-2198.
  4. Stay on the call at least 11 seconds (duration billing threshold),
     then hang up.

WHAT TO VERIFY AFTER THE CALL (admin)
  /admin/calls — newest call should show:
    - campaign 3093, contract 4502 (Jason Tester13 - Dev - 1 FEX)
    - impression attribution (utm tags if you added them)
    - callSale fundingSource = prepaid_sku
    - buyerSku leadsRemaining 1 -> 0

NOTES
  - The SKU has exactly ONE call of prepaid inventory, so the first
    qualifying call consumes it. Repeat calls within 30 days route as
    exempt (affinity) by design.
  - The debug panel + its <script> block are test-only. Delete the
    marked block for anything public-facing. The only required line is:

    <script src="https://theleadrouter.com/dni/ce52c4d5-a439-40ed-b95a-346238fa7f62.js"></script>
