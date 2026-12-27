# বাংলাদেশের চাকরির খবর

Bangladesh Job Hunter — সরকারি, ব্যাংক, বেসরকারি, NGO ও আন্তর্জাতিক চাকরির খবর অনার্স ও ফ্রেশ গ্র্যাজুয়েটদের জন্য।

Static site: `index.html` (data embedded) + `data.json`. Deploy on Vercel as a static project — no build step needed.

Features: search, category tabs, fresher filter, saved jobs (localStorage), newspaper links, BCS headline panel.

Expired jobs are not shown: listings whose deadline has passed are removed from `data.json`/embedded data and filtered out in JS (deadline >= today), so counts, search, saved and tracker views only include currently open circulars. On 2026-12-27, 13 expired listings were removed, leaving 25 open jobs.

Foreign (abroad) jobs: "বিদেশি চাকরি" category shows overseas listings (Middle East/Europe/Asia) plus route cards (EPS Korea, Japan SSW, Malaysia BOESL zero-cost, BOESL/OEP, Italy Decreto Flussi) with scam warnings — never pay agents.
