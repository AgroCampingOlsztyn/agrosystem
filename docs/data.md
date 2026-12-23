# System data and business information

[Wersja polska](data.pl.md)

## Working with the client

The campsite is the client of the system, and the guest is the client of the campsite. The table shows what data each step leaves and which business question it answers.

| Step | Data in the system | Business question |
|---|---|---|
| Guest asks about a stay | channel, language, stay dates, response time | How many enquiries become bookings? Does a faster reply change that? |
| Guest books | booking source, booking date, arrival, departure, party size | Which channel brings the most nights? How far ahead do guests book? |
| Reception assigns a pitch | pitch, vehicle type, electricity | Which pitches earn the most? How many pitches need electricity? |
| Guest arrives | country, number of nights | Which languages should advertising use? |
| Guest pays | amount, payment method, day | What is the revenue per night? How much cash should be in the till? |
| Campsite looks for grants | announcement, deadline, AI model rating | Which call is worth an application? |

## Example: which channel sells best

The numbers in this table are invented. They show the calculation, not the results of the campsite.

| Channel | Bookings | Nights | Revenue (PLN) | Commission | After commission (PLN) | Per night (PLN) | Nights per booking |
|---|---|---|---|---|---|---|---|
| Website | 40 | 120 | 14,400 | 0% | 14,400 | 120 | 3.0 |
| Camping portal | 25 | 50 | 6,500 | 10% | 5,850 | 117 | 2.0 |
| Phone and e-mail | 10 | 40 | 4,400 | 0% | 4,400 | 110 | 4.0 |

Business information from the example: the website brings the most nights and the highest revenue per night, and phone and e-mail guests stay the longest. Decision to consider: how much of the advertising budget each channel gets.

## Development data

| Part | Commits | Weight | Lines of code without tests |
|---|---|---|---|
| Website | 560 | 25.7% | 19,574 |
| Documentation | 539 | 24.7% | Markdown files |
| Reception backend | 361 | 16.5% | 27,771 |
| Scripts and services | 274 | 12.6% | 21,189 |
| Reception panel | 267 | 12.2% | 23,886 |
| Booking API | 181 | 8.3% | 7,924 |

What it says:

- Tests are 62,633 of 163,608 lines, which is 38%. A machine checks a change before it reaches the reception.
- Weights can split a cost. Example: from a budget of PLN 10,000, the Booking API takes PLN 830 and the website PLN 2,570.
- Every fourth change is documentation, so a new person can learn the system from it.

History of this repository, with a link to each commit: [commits/main](https://github.com/AgroCampingOlsztyn/agrosystem/commits/main).
