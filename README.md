# QA Bug Report Portfolio

Manual testing project targeting two live demo applications: OrangeHRM and SauceDemo. The goal was to identify, document, and categorize real bugs found through exploratory and structured manual testing.

---

## Applications Under Test

| Application | URL | Type |
|---|---|---|
| OrangeHRM | https://opensource-demo.orangehrmlive.com | HR Management System |
| SauceDemo | https://www.saucedemo.com | E-commerce Demo |

---

## Bug Summary

| Bug ID | Title | Application | Module | Severity | Status |
|---|---|---|---|---|---|
| [BUG-001](./Bug_1) | Name Fields Accept Special Characters Without Validation | OrangeHRM | PIM / Personal Details | Minor | Open |
| [BUG-002](./Bug_2) | Employee ID Field Accepts Letters and Special Characters | OrangeHRM | PIM / Add Employee | Minor | Open |
| [BUG-003](./Bug_3) | Date of Birth Field Accepts Future Dates Without Validation | OrangeHRM | PIM / Personal Details | Minor | Open |
| [BUG-004](./Bug_4) | All Product Images Display a Dog Instead of Correct Product Image | SauceDemo | Products / Inventory | Trivial | Open |
| [BUG-005](./Bug_5) | Remove Button Does Not Function on Inventory Page | SauceDemo | Products / Inventory | Major | Open |
| [BUG-006](./Bug_6) | Product Links Navigate to Incorrect Product Pages | SauceDemo | Products / Inventory | Major | Open |
| [BUG-007](./Bug_7) | Sort Dropdown Arrow Button Does Not Respond to Clicks | SauceDemo | Products / Inventory | Major | Open |
| [BUG-008](./Bug_8) | Certain Products Cannot Be Added to Cart | SauceDemo | Products / Inventory | Critical | Open |
| [BUG-009](./Bug_9) | Menu Icon Displayed at Incorrect Angle in Navigation Bar | SauceDemo | Navigation | Trivial | Open |
| [BUG-010](./Bug_10) | Cart Icon Incorrectly Positioned and Slanted in Navigation Bar | SauceDemo | Navigation | Trivial | Open |

---

## Severity Breakdown

| Severity | Count |
|---|---|
| Critical | 1 |
| Major | 3 |
| Minor | 3 |
| Trivial | 3 |
| **Total** | **10** |

---

## What I Tested

- Input field validation across name, ID, and date fields
- Form submission behavior with invalid and edge case data
- Cart functionality including adding and removing items
- Product navigation and routing accuracy
- Sort and filter controls
- UI consistency and visual alignment across user accounts

---

## Key Findings

OrangeHRM accepts invalid input in several critical employee record fields with no validation feedback, which could lead to data integrity issues over time. SauceDemo's `problem_user` and `visual_user` accounts surface a range of functional and UI bugs including broken cart controls, incorrect product routing, and misaligned interface elements. The most severe finding was BUG-008, where specific products cannot be added to the cart at all, completely blocking the core purchase flow for those items.

---

## Tools Used

- Microsoft Edge
- Windows 11
- Manual exploratory testing
- Structured test cases based on field validation, navigation, and UI checks

---

## Screenshots

All screenshots are stored in the `Bug_Report_Screenshots/` folder and referenced within each individual bug report.
