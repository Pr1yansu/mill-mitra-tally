# Mill Mitra Tally Connector

Accountants at the mill work in Tally. This program runs on their computer, takes purchases and sales from Mill Mitra and enters them in Tally as vouchers.

Client work at Runtime Solutions, so the code is private. This page covers what it does and what I built.

## What I built

- **Vouchers.** Purchases and sales with claims, deductions, retention and GST details.
- **Ledger sync.** Reads ledgers and the daybook back out of Tally.
- **Review screen.** The accountant checks a voucher, sends it, and sees why Tally rejected one.
- **Local record.** Each attempt is saved in SQLite.

## Stack

Java, Spring Boot, Thymeleaf, SQLite, Tally XML

---

Priyansu Chowdhury · [GitHub](https://github.com/Pr1yansu) · [LinkedIn](https://linkedin.com/in/priyansu-chowdhury)
