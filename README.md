<img src="./assets/profile-header.svg" width="100%" alt="Angesom Zeru — Software engineering, backend systems and applied AI">

I'm **Angesom**, a software engineering student who builds Python APIs and developer tools. I’m interested in how people make decisions with imperfect data. In my face-matching project, I wanted to know when an operator could trust a result and when the system should ask for another photo.

[Email me](mailto:azeru11@gmail.com) · [Explore my repositories](https://github.com/Angesomz?tab=repositories)

## Featured project · INSA Identity System

I built a React and FastAPI workspace for enrolling identities and comparing faces. **Verification** compares a photo with the single record attached to a claimed ID. **Identification** searches the gallery and sends close calls for review when the two best candidates score too similarly.

| Verification trial | Observed outcome |
| --- | --- |
| **500 same-person attempts** | 290 passed automatically, 23 needed review, five scored below the threshold, and 182 needed a new capture. |
| **500 different-person attempts** | 358 scored no match and 142 needed a new capture. The system accepted no incorrect claim in this test split. |

Multiple faces accounted for **271 of 283 unusable photos**. That makes a single-person framing prompt the first improvement I would test. Adjusting a similarity threshold cannot help a photo that never reaches the matcher.

[Architecture and screenshots](https://github.com/Angesomz/Identity-System#architecture) · [Evaluation and reproduction steps](https://github.com/Angesomz/Identity-System/blob/main/docs/evaluation.md)

## More projects

- **PyQualScan** finds Python correctness issues and shows the source line behind each finding. Try the mutable-default example in the browser, or scan a repository from the CLI and export the results as SARIF. [Try the example](https://github.com/Angesomz/Pyqual-scanner#try-a-finding)
- **Sheger Market** is a React and Django marketplace for Ethiopian growers and shoppers. A grower can list produce by the kilogram, bunch, or pack. A shopper can compare prices in birr and place a cash-on-delivery order. [Tour the marketplace](https://github.com/Angesomz/Sheger_Market#guided-tour)
- **HotelMS** connects guest reservations, front-desk check-in, and occupancy reporting. The Vue interface and Firebase backend give guests, staff, and administrators separate workflows. [Explore the booking system](https://github.com/Angesomz/Hotel-management-system#guest-experience)

## Tools I work with

**Backend and data** &nbsp; `Python` · `FastAPI` · `Django` · `PostgreSQL`<br>
**Interfaces** &nbsp; `JavaScript` · `React` · `Vue`<br>
**Computer vision and testing** &nbsp; `OpenCV` · `ONNX Runtime` · `pytest`

I'm interested in backend and applied AI engineering opportunities. If one of these projects overlaps with your team's work, [get in touch](mailto:azeru11@gmail.com).
