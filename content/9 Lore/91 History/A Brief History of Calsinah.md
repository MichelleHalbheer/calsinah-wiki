---
publish: true
type: history
related_events: []
related_eras: []
tags:
  - history
date-created: 2026-11-16T14:54
date-updated: 2026-12-15T12:29
---

# A Brief History of Calsinah

A brief history of [[Calsinah]] as recorded by [[Ara'ash Om'rehn]] in their book [[On Times and Lifes Past]]

```dataviewjs
const TIMELINE = "History of Calsinah";

function parseFcDate(fcDate) {
    if (!fcDate) return null;
    const m = String(fcDate).match(/^(-?\d+)-(\d+)-(\d+)$/);
    if (!m) return null;
   
    return {
        year: Number(m[1]),
        month: Number(m[2]),
        day: Number(m[3])
    };
}

function compareFcDates(a, b) {
    const da = parseFcDate(a);
    const db = parseFcDate(b);
   
    if (!da || !db) return 0;

    if (da.year !== db.year) return da.year - db.year;

    if (da.month !== db.month) return da.month - db.month;

    return da.day - db.day;
}

function inEra(eventDate, eraStart, eraEnd) {
    return (
        compareFcDates(eventDate, eraStart) >= 0 &&
        compareFcDates(eventDate, eraEnd) <= 0
    );

}

async function getEventBody(page) {
    const file = app.vault.getAbstractFileByPath(page.file.path);
    let text = await app.vault.cachedRead(file);

    // Remove frontmatter
	text = text.replace(/^---\n[\s\S]*?\n---\n*/, "");

	// Remove leading H1
	text = text.replace(/^# .*?\n+/m, "");
   
    const marker = "%%aat-event-end-of-body%%";
    const idx = text.indexOf(marker);

    if (idx >= 0)
        text = text.substring(0, idx);

    return text
		// [[Target#Heading|Display]] → Display
	    .replace(/\[\[[^|\]]+\|([^\]]+)\]\]/g, "$1")
	    // [[Target#Heading]] → Target
	    .replace(/\[\[([^#|\]]+)(?:#[^\]]*)?\]\]/g, "$1")
	    .replace(/\n+/g, " ")
	    .replace(/\|/g, "\\|")
	    .replace(/:/g, " -")
	    .trim();;
}

const eras = dv.pages()
		    .where(p =>
		        p.type == "historical_era" &&
		        p["aat-render-enabled"] === true &&
		        p["aat-timelines"] &&
		        p["aat-timelines"].includes(TIMELINE)
		    )
		    .array()
		    .sort((a, b) =>
			    compareFcDates(a["fc-date"], b["fc-date"])
		    );

const events = dv.pages()
			    .where(p =>
			        p.type == "historical_event" &&
			        p["aat-render-enabled"] === true &&
			        p["aat-timelines"] &&
			        p["aat-timelines"].includes(TIMELINE)
			    );

let mermaid = "timeline TD\n";

for (const era of eras) {
	const eraStart = parseFcDate(era["fc-date"]);
	const eraEnd = parseFcDate(era["fc-end"]);

	let eraStartString;
	let eraEndString;

	if (eraStart != null) {
		const eraStartYear = eraStart.year;
		if (eraStartYear >= 0) {
			eraStartString = `${eraStartYear} AFL`;
		} else {
			eraStartString = `${Math.abs(eraStartYear)} BFL`;
		}
	} else {
		eraStartString = "The Beginning of Time";
	}

	if (eraEnd != null) {
		const eraEndYear = eraEnd.year;
		if (eraEndYear >= 0) {
			eraEndString = `${eraEndYear} AFL`;
		} else {
			eraEndString = `${Math.abs(eraEndYear)} BFL`;
		}
	} else {
		eraEndString = "Today"
	}

    const eraTitle =
        `${era.file.name} • (${eraStartString} → ${eraEndString})`;
    mermaid += `    section ${eraTitle}\n`;

    const eraEvents = events
        .where(e => inEra(
            e["fc-date"],
            era["fc-date"],
            era["fc-end"]
        ))
        .array()
        .sort((a, b) =>
        compareFcDates(a["fc-date"], b["fc-date"]));

    for (const event of eraEvents) {
        const body = await getEventBody(event);
       
        const eventStart = parseFcDate(event["fc-date"]);
		const eventEnd = parseFcDate(event["fc-end"]);

		let eventStartString;
		let eventEndString;

		if (eventStart != null) {
			const eventStartYear = eventStart.year;
			if (eventStartYear >= 0) {
				eventStartString = `${eventStartYear} AFL`;
			} else {
				eventStartString = `${Math.abs(eventStartYear)} BFL`;
			}
		} else {
			eventStartString = "The Beginning of Time";
		}

		if (eventEnd != null) {
			const eventEndYear = eventEnd.year;
			if (eventEndYear >= 0) {
				eventEndString = `${eventEndYear} AFL`;
			} else {
				eventEndString = `${Math.abs(eventEndYear)} BFL`;
			}
		} else {
			eventEndString = "Today"
		}
        const dateLabel =
            event["fc-end"] &&
            event["fc-end"] !== event["fc-date"]
                ? `${eventStartString} → ${eventEndString}`
                : `${eventStartString}`;

        const title =
            `${event.file.name} • (${dateLabel})`;
        mermaid += `        ${title} : ${body}\n`;
    }
    mermaid += "\n";
}

dv.paragraph(
`~~~mermaid

${mermaid}

~~~`
);

function extractNoteName(label) {
    return label.split("•")[0].trim();
}

// Era headers
document.querySelectorAll("g.pele-section").forEach(section => {
    const note = extractNoteName(section.dataset.id ?? "");
    if (!note) return;
    section.style.cursor = "pointer";
    section.addEventListener("click", () => {
        app.workspace.openLinkText(note, "", false);
    });
});

// Event boxes AND event text
document.querySelectorAll("g.pele-period").forEach(period => {
    const note = extractNoteName(period.dataset.id ?? "");
    if (!note) return;
    period.style.cursor = "pointer";
    period.addEventListener("click", e => {
        e.stopPropagation();
        app.workspace.openLinkText(note, "", false);
    });
});
```

## Origins

## Development

## Major Turning Points

## Legacy

## Related Events

## Notes
