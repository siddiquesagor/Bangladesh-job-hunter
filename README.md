# বাংলাদেশের চাকরির খবর

Bangladesh Job Hunter — সরকারি, ব্যাংক, বেসরকারি, NGO ও আন্তর্জাতিক চাকরির খবর অনার্স ও ফ্রেশ গ্র্যাজুয়েটদের জন্য।

Static site: `index.html` (data embedded) + `data.json`. Deploy on Vercel as a static project — no build step needed.

Features: search, category tabs, fresher filter, saved jobs (localStorage), newspaper links, BCS headline panel.

Expired jobs are not shown: listings whose deadline has passed are removed from `data.json`/embedded data and filtered out in JS (deadline >= today), so counts, search, saved and tracker views only include currently open circulars. On 2026-12-27, 13 expired listings were removed, leaving 25 open jobs.

Foreign (abroad) jobs: "বিদেশি চাকরি" category shows overseas listings (Middle East/Europe/Asia) plus route cards (EPS Korea, Japan SSW, Malaysia BOESL zero-cost, BOESL/OEP, Italy Decreto Flussi) with scam warnings — never pay agents.

Expanded foreign jobs (27 Dec 2026): 31 additional overseas listings added (Gulf 12, Asia 9, Europe/Cruise 10) grouped by region in the বিদেশি চাকরি category — 33 foreign listings total with the earlier Qatar/UAE pair. Sponsorship is rarely guaranteed; cards flag sponsorship uncertainty, UAE Bangladeshi-visa restrictions, and Maldives quota/permit warnings. Never pay agents.
