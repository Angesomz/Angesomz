<img src="./assets/profile-header.svg" width="100%" alt="Angesom Zeru · Engineering casebook · Backend systems and applied AI">

I'm **Angesom**, a software engineering student who builds Python APIs and developer tools. I like the moment when two plausible answers disagree. In my face-matching work, that happens when two people both score highly against the same photo. You can try that decision below.

[Try the matching experiment](#the-ambiguity-test) · [Browse the projects](#project-files) · [Email me](mailto:azeru11@gmail.com)

## The ambiguity test

One photo. Two candidate records. **Would you accept the first candidate?** My identity system uses three settings for gallery search. Review starts at **0.40**, acceptance starts at **0.55**, and the leader needs a **0.05** gap. Open each comparison to see what the operator gets. These are illustrative scores from the same policy.

<details>
<summary><strong>A scores 0.68. B scores 0.65.</strong> &nbsp; Reveal the decision</summary>

<img src="./assets/match-close.svg" width="680" alt="Send for review. Both candidates clear 0.55, but their gap is only 0.03.">

Both scores clear the acceptance threshold. A leads by only **0.03**, so the operator gets a review case. Returning only the top candidate would hide the ambiguity.

</details>
<details>
<summary><strong>Keep A at 0.68. Move B to 0.56.</strong> &nbsp; What changes?</summary>

<img src="./assets/match-separated.svg" width="680" alt="Accept candidate A. Its 0.12 lead exceeds the required margin.">

A's score is identical to the first comparison. The lead grows to **0.12**, which clears the margin and changes the decision to an accepted candidate.

</details>
<details>
<summary><strong>A scores 0.38. B scores 0.34.</strong> &nbsp; Does rank matter?</summary>

<img src="./assets/match-low.svg" width="680" alt="No match. The leader scores 0.38, below the 0.40 review threshold.">

A still ranks first, but its score falls below the review floor. The operator gets **no match**.

</details>

<details>
<summary><strong>Open the field notes</strong> &nbsp; What happened on 1,000 labeled verification attempts?</summary>

Gallery search compares candidates. Claimed-ID verification compares a single enrolled record. Here is what I measured for verification.

| Trial | Accepted | Review | No match | Capture retry |
| --- | ---: | ---: | ---: | ---: |
| 500 same-person attempts | 290 | 23 | 5 | 182 |
| 500 different-person attempts | 0 | 0 | 358 | 142 |

The result that changed my priorities was upstream of matching. **271 of 283 unusable photos contained multiple detected faces.** A framing prompt is the first improvement I would test. Lowering a similarity threshold cannot help an image that never reaches comparison. [Evaluation and reproduction steps](https://github.com/Angesomz/Identity-System/blob/main/docs/evaluation.md)

</details>

[Explore the INSA Identity System](https://github.com/Angesomz/Identity-System#architecture) · [Read the decision code](https://github.com/Angesomz/Identity-System/blob/main/services/matching/decision_engine.py)

## Project files

<a href="https://github.com/Angesomz/Pyqual-scanner#try-a-finding"><img src="./assets/scanner.svg" width="32%" alt="Explore PyQualScan, a Python code-quality tool"></a>
<a href="https://github.com/Angesomz/Sheger_Market#guided-tour"><img src="./assets/market.svg" width="32%" alt="Tour Sheger Market, an Ethiopian farmers market"></a>
<a href="https://github.com/Angesomz/Hotel-management-system#guest-experience"><img src="./assets/hotel.svg" width="32%" alt="Explore HotelMS, a hotel booking and front-desk system"></a>

<details>
<summary><strong>PyQualScan</strong> &nbsp; Why does the second call remember the first?</summary>

```python
def add_tag(tag, tags=[]):
    tags.append(tag)
    return tags

add_tag("api")
add_tag("tests")
```

The second call returns `["api", "tests"]`. Python creates the default list once, when the function is defined. My scanner points to the offending line so you can fix it and rerun the check. It works in the browser or from the CLI, with SARIF export for code review. [Try the finding and fix](https://github.com/Angesomz/Pyqual-scanner#try-a-finding)

</details>
<details>
<summary><strong>Sheger Market</strong> &nbsp; What does a price in birr actually buy?</summary>

A kilogram of carrots, a bunch of herbs, and a pack of produce are different units. In this React and Django market, growers specify the selling unit when they publish a listing. Shoppers can see what they are buying before they place a cash-on-delivery order. [Walk through a grower or shopper session](https://github.com/Angesomz/Sheger_Market#guided-tour)

</details>
<details>
<summary><strong>HotelMS</strong> &nbsp; Should a room under maintenance count toward occupancy?</summary>

The front-desk dashboard excludes rooms under maintenance from the occupancy denominator. Guests use the booking flow, staff manage arrivals and departures, and administrators can inspect the underlying reservation register. The application uses Vue and Firebase. [Inspect the reporting rules](https://github.com/Angesomz/Hotel-management-system#front-desk-and-reporting)

</details>

## Work with me

I’m interested in **backend and applied AI engineering opportunities**. My project stack includes Python, FastAPI, Django, PostgreSQL, React, Vue, OpenCV, ONNX Runtime, and pytest.

[Get in touch](mailto:azeru11@gmail.com) · [All repositories](https://github.com/Angesomz?tab=repositories)
