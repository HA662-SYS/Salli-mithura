# Salli Mithura — Feature Status / විශේෂාංග තත්ත්වය

| No. | Feature | Status in this PWA |
|---|---|---|
| 5 | SMS expense detection | **Partial:** paste, parse, edit, credit/debit identification, date detection and duplicate check. No automatic SMS inbox access. |
| 6 | Bills and reminders | **Partial:** one-time/weekly/monthly due dates, paid status and due-soon/overdue alerts. Browser notifications are checked while the app is open/active. |
| 7 | Smart budget alerts | **Implemented in PWA:** editable 3-stage thresholds, daily cap, dashboard alerts and optional notifications. |
| 8 | Saving Garden | **Implemented in PWA:** goal progress, tree stages, animations, milestones and monthly saving estimate. |
| 9 | Advanced reports | **Implemented in PWA:** yearly summary, category breakdown, income/expense/savings chart, full CSV export and print/PDF. |
| 10 | Loans and Seettu | **Implemented with calculation limits:** balances, payments, due reminders, seettu payout date and indicative interest estimate. Not a lender-grade amortisation schedule. |
| 11 | Android home-screen widget | **Quick-view shortcut included:** `widget.html` shares the browser's local data. A real Android widget requires native Android development. |
| 12 | Voice expense entry | **Browser-dependent:** SpeechRecognition integration with English/Sinhala locale options; microphone permission and browser speech support are required. |

## Native Android work still required

1. Read incoming SMS automatically and prompt for transaction approval.
2. Schedule reminders reliably while the PWA is closed.
3. Build a real Android home-screen widget.
4. Guarantee offline Sinhala/English voice recognition across devices.

The PWA does not claim these native capabilities are already complete.
