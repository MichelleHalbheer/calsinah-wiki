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

<!-- ORIGINAL BLOCK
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
-->

<div class="block-language-dataviewjs node-insert-event" style="overflow-x: auto;"><p><span><div class="mermaid node-insert-event"><svg aria-roledescription="timeline" class="pele pele-timeline" fill="var(--_fg)" height="4636" role="graphics-document document" style='max-width:100%;height:auto;--_bg:var(--pele-bg,#fff);--_fg:var(--pele-fg,#1f1f1f);--_m:var(--pele-muted,#6e6e6e);--_l:var(--pele-line,#1f1f1f);--_s:var(--pele-surface,#f3f3f3);--_a:var(--pele-surface-alt,#e6e6e6);--_b:var(--pele-border,#8a8a8a);--_c:var(--pele-accent,#5b7bd5);color:var(--_fg);--_r:var(--pele-radius,4px);--_hw:var(--pele-heading-weight,bold);--_fm:var(--pele-font-mono,"its-Fira Code", "Fira Code", Inter);font:16px sans-serif;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;font-family:var(--pele-font,"its-Bookerly", "Bookerly", Inter)' viewbox="0 0 528 4636" width="528" xmlns="http://www.w3.org/2000/svg"><path class="pele-axis" d="M204,8V4621" fill="none" stroke="var(--_l)"></path><path class="pele-marker" d="M204,4628L200.64,4620L207.36,4620Z" fill="var(--_l)" stroke="none"></path><g class="pele-cluster pele-section" data-id="The Compounding • (200000 BFL → 90001 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-1,#4c78a8)" height="40" style="rx:var(--_r)" width="512" x="8" y="8"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="33.6">The Compounding • (200000 BFL → 90001 BFL)</tspan></text></g><g class="pele-cluster pele-section" data-id="The Draconic Ages • (90000 BFL → 54001 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-2,#f58518)" height="40" style="rx:var(--_r)" width="512" x="8" y="68"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="93.6">The Draconic Ages • (90000 BFL → 54001 BFL)</tspan></text><g class="pele-node pele-period" data-id="Birth of Bahamut and Tiamat • (90000 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-2,#f58518)" height="79" style="rx:var(--_r)" width="176" x="8" y="187.5"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="211.6">Birth of Bahamut</tspan><tspan x="96" y="232.6">and Tiamat •</tspan><tspan x="96" y="253.6">(90000 BFL)</tspan></text><path class="pele-edge" d="M184,227H204M218,227H232M204,227H218V227" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="227" fill="var(--pele-series-2,#f58518)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-2,#f58518)" fill-opacity="0.16" height="214" style="rx:var(--_r)" width="288" x="232" y="120"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="141.9">From the essence of the elements twin</tspan><tspan x="376" y="159.9">deities were born. And though both</tspan><tspan x="376" y="177.9">stemmed from the same essence, they</tspan><tspan x="376" y="195.9">were like two sides of a coin. One was</tspan><tspan x="376" y="213.9">known as Bahamut, the Platinum</tspan><tspan x="376" y="231.9">Dragon, the god of justice and nobility.</tspan><tspan x="376" y="249.9">The other became known as Tiamat,</tspan><tspan x="376" y="267.9">the Queen of Chaos, goddess of wealth,</tspan><tspan x="376" y="285.9">greed and vengeance. The twin gods</tspan><tspan x="376" y="303.9">would forever oppose each other and so</tspan><tspan x="376" y="321.9">would their spawn.</tspan></text></g></g><g class="pele-node pele-period" data-id="Birth of Dragonkind • (80000 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-2,#f58518)" height="79" style="rx:var(--_r)" width="176" x="8" y="430.5"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="454.6">Birth of</tspan><tspan x="96" y="475.6">Dragonkind •</tspan><tspan x="96" y="496.6">(80000 BFL)</tspan></text><path class="pele-edge" d="M184,470H204M218,470H232M204,470H218V470" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="470" fill="var(--pele-series-2,#f58518)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-2,#f58518)" fill-opacity="0.16" height="232" style="rx:var(--_r)" width="288" x="232" y="354"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="375.9">From the first deities of Calsinah</tspan><tspan x="376" y="393.9">spawned the first sentient life. In their</tspan><tspan x="376" y="411.9">own image they created dragonkind.</tspan><tspan x="376" y="429.9">Tiamat formed the Chromatic Dragons,</tspan><tspan x="376" y="447.9">who follow her goals, while Bahamut</tspan><tspan x="376" y="465.9">created the Metallic Dragons in his</tspan><tspan x="376" y="483.9">likeness. Despite always opposing each</tspan><tspan x="376" y="501.9">other and persisting conflict, for many</tspan><tspan x="376" y="519.9">millennia, dragonkind would life in</tspan><tspan x="376" y="537.9">relativ peace and share Calsinah with</tspan><tspan x="376" y="555.9">each other and their forefathers of the</tspan><tspan x="376" y="573.9">elements.</tspan></text></g></g></g><g class="pele-cluster pele-section" data-id="The Age of Divinity • (54000 BFL → 23001 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-3,#54a24b)" height="40" style="rx:var(--_r)" width="512" x="8" y="606"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="631.6">The Age of Divinity • (54000 BFL → 23001 BFL)</tspan></text></g><g class="pele-cluster pele-section" data-id="The First Sundering • (23000 BFL → 10001 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-4,#e45756)" height="40" style="rx:var(--_r)" width="512" x="8" y="666"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="691.6">The First Sundering • (23000 BFL → 10001 BFL)</tspan></text></g><g class="pele-cluster pele-section" data-id="The High Age • (10000 BFL → 5001 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-5,#72b7b2)" height="40" style="rx:var(--_r)" width="512" x="8" y="726"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="751.6">The High Age • (10000 BFL → 5001 BFL)</tspan></text><g class="pele-node pele-period" data-id="The Investiture • (10000 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-5,#72b7b2)" height="58" style="rx:var(--_r)" width="176" x="8" y="865"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="889.1">The Investiture •</tspan><tspan x="96" y="910.1">(10000 BFL)</tspan></text><path class="pele-edge" d="M184,894H204M218,894H232M204,894H218V894" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="894" fill="var(--pele-series-5,#72b7b2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-5,#72b7b2)" fill-opacity="0.16" height="232" style="rx:var(--_r)" width="288" x="232" y="778"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="799.9">When at the end of The First Sundering</tspan><tspan x="376" y="817.9">the veil between planes briefly</tspan><tspan x="376" y="835.9">collapsed, the land got suffused by</tspan><tspan x="376" y="853.9">otherworldly energy, leaving behind</tspan><tspan x="376" y="871.9">powerful ley lines and magically affine</tspan><tspan x="376" y="889.9">creatures such as the Elves, Dwarves</tspan><tspan x="376" y="907.9">and Gnomes got invested by the energy</tspan><tspan x="376" y="925.9">of other realms. In most places the veil</tspan><tspan x="376" y="943.9">was restored by the winning gods</tspan><tspan x="376" y="961.9">quickly, but in some places the veil</tspan><tspan x="376" y="979.9">remains broken or thinned, leaving</tspan><tspan x="376" y="997.9">behind gateway to other planes.</tspan></text></g></g></g><g class="pele-cluster pele-section" data-id="The Second Sundering • (5000 BFL → 2301 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-6,#eeca3b)" height="40" style="rx:var(--_r)" width="512" x="8" y="1030"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="1055.6">The Second Sundering • (5000 BFL → 2301 BFL)</tspan></text></g><g class="pele-cluster pele-section" data-id="The Age of Transformation • (2300 BFL → 0 AFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="40" style="rx:var(--_r)" width="512" x="8" y="1090"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="1115.6">The Age of Transformation • (2300 BFL → 0 AFL)</tspan></text><g class="pele-node pele-period" data-id="Arcane Revolution of Aashin • (764 BFL → 759 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="79" style="rx:var(--_r)" width="176" x="8" y="1209.5"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="1233.6">Arcane Revolution</tspan><tspan x="96" y="1254.6">of Aashin • (764</tspan><tspan x="96" y="1275.6">BFL → 759 BFL)</tspan></text><path class="pele-edge" d="M184,1249H204M218,1249H232M204,1249H218V1249" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="1249" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="214" style="rx:var(--_r)" width="288" x="232" y="1142"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="1163.9">The Arcane Revolution of Aashin</tspan><tspan x="376" y="1181.9">followed the year long mistreatment of</tspan><tspan x="376" y="1199.9">mages in the Aashin Sovereignty. In the</tspan><tspan x="376" y="1217.9">process the Aashin royal family was</tspan><tspan x="376" y="1235.9">executed and the Triumvirate of</tspan><tspan x="376" y="1253.9">Lysoov was established as the new</tspan><tspan x="376" y="1271.9">governing body. The Aashin</tspan><tspan x="376" y="1289.9">Sovereignty was renamed to the</tspan><tspan x="376" y="1307.9">Dominion of Riaaroshin and was ruled</tspan><tspan x="376" y="1325.9">as a magocracy following the</tspan><tspan x="376" y="1343.9">revolution.</tspan></text></g></g><g class="pele-node pele-period" data-id="Birth of Iahl • (709 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="58" style="rx:var(--_r)" width="176" x="8" y="1400"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="1424.1">Birth of Iahl • (709</tspan><tspan x="96" y="1445.1">BFL)</tspan></text><path class="pele-edge" d="M184,1429H204M218,1429H232M204,1429H218V1429" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="1429" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="106" style="rx:var(--_r)" width="288" x="232" y="1376"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="1397.9">Iahl was a sorcerer born to tremendous</tspan><tspan x="376" y="1415.9">power and talent. He would hone his</tspan><tspan x="376" y="1433.9">powers relentlessly, eventuall</tspan><tspan x="376" y="1451.9">ascending to godhood and becoming</tspan><tspan x="376" y="1469.9">the god king of the Vibrosyhn Empire.</tspan></text></g></g><g class="pele-node pele-period" data-id="Founding of the College of Ascendancy • (621 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="100" style="rx:var(--_r)" width="176" x="8" y="1595"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="1619.1">Founding of the</tspan><tspan x="96" y="1640.1">College of</tspan><tspan x="96" y="1661.1">Ascendancy • (621</tspan><tspan x="96" y="1682.1">BFL)</tspan></text><path class="pele-edge" d="M184,1645H204M218,1645H232M204,1645H218V1645" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="1645" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="286" style="rx:var(--_r)" width="288" x="232" y="1502"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="1523.9">Among the Triumvirate of Lysoov's</tspan><tspan x="376" y="1541.9">primary goals was the study and</tspan><tspan x="376" y="1559.9">improvement of the arcane arts. As</tspan><tspan x="376" y="1577.9">such, the second generation of the</tspan><tspan x="376" y="1595.9">Triumvirate established the College of</tspan><tspan x="376" y="1613.9">Ascendancy in Jiimar. It was</tspan><tspan x="376" y="1631.9">established with twelve faculties,</tspan><tspan x="376" y="1649.9">specializing in different aspects of the</tspan><tspan x="376" y="1667.9">arcane, though they were distinct from</tspan><tspan x="376" y="1685.9">the schools of magic as they are known</tspan><tspan x="376" y="1703.9">today.  The college was the most</tspan><tspan x="376" y="1721.9">prestigious institution in the</tspan><tspan x="376" y="1739.9">Dominion of Riaaroshin and developed</tspan><tspan x="376" y="1757.9">tremendous political influence over the</tspan><tspan x="376" y="1775.9">time if it's existence.</tspan></text></g></g><g class="pele-node pele-period" data-id="The Extinguishment • (602 BFL → 594 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="100" style="rx:var(--_r)" width="176" x="8" y="1919"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="1943.1">The</tspan><tspan x="96" y="1964.1">Extinguishment •</tspan><tspan x="96" y="1985.1">(602 BFL → 594</tspan><tspan x="96" y="2006.1">BFL)</tspan></text><path class="pele-edge" d="M184,1969H204M218,1969H232M204,1969H218V1969" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="1969" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="322" style="rx:var(--_r)" width="288" x="232" y="1808"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="1829.9">The Vibrosyhn Martial Court outlawed</tspan><tspan x="376" y="1847.9">the use of magic for any use other than</tspan><tspan x="376" y="1865.9">purposes of state, calling for all mages</tspan><tspan x="376" y="1883.9">to register with the government. Any</tspan><tspan x="376" y="1901.9">mage presumed to be using the arcane</tspan><tspan x="376" y="1919.9">arts outside of approved uses was</tspan><tspan x="376" y="1937.9">arrested and executed without trial. In</tspan><tspan x="376" y="1955.9">597 BFL the use of magic was banned</tspan><tspan x="376" y="1973.9">completely and all mages were to be</tspan><tspan x="376" y="1991.9">executed. Already, many of the more</tspan><tspan x="376" y="2009.9">resourceful casters had gone into</tspan><tspan x="376" y="2027.9">hiding, with more following after the</tspan><tspan x="376" y="2045.9">ban. This policy would eventually lead</tspan><tspan x="376" y="2063.9">to an uprising led by a group of exiled</tspan><tspan x="376" y="2081.9">archmages, who had called upon Iahl</tspan><tspan x="376" y="2099.9">to aid them, resulting in Iahl taking the</tspan><tspan x="376" y="2117.9">Vibrosyhn throne as god king.</tspan></text></g></g><g class="pele-node pele-period" data-id="Ascension of Iahl • (598 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="58" style="rx:var(--_r)" width="176" x="8" y="2192"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="2216.1">Ascension of Iahl •</tspan><tspan x="96" y="2237.1">(598 BFL)</tspan></text><path class="pele-edge" d="M184,2221H204M218,2221H232M204,2221H218V2221" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="2221" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="142" style="rx:var(--_r)" width="288" x="232" y="2150"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="2171.9">The powerful sorcerer Iahl was known</tspan><tspan x="376" y="2189.9">to aid any in need using his powers.</tspan><tspan x="376" y="2207.9">Additionally, he was well known for</tspan><tspan x="376" y="2225.9">developing unique spells or amenities</tspan><tspan x="376" y="2243.9">of the arcane. In 598 BFL he ascended</tspan><tspan x="376" y="2261.9">to godhood, making him the god of</tspan><tspan x="376" y="2279.9">progress and benevolence.</tspan></text></g></g><g class="pele-node pele-period" data-id="The Spring of Mages • (594 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="58" style="rx:var(--_r)" width="176" x="8" y="2426"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="2450.1">The Spring of</tspan><tspan x="96" y="2471.1">Mages • (594 BFL)</tspan></text><path class="pele-edge" d="M184,2455H204M218,2455H232M204,2455H218V2455" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="2455" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="286" style="rx:var(--_r)" width="288" x="232" y="2312"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="2333.9">Following the total ban of magic by the</tspan><tspan x="376" y="2351.9">Vibrosyhn Martial Court and the brutal</tspan><tspan x="376" y="2369.9">persecution of mages in the Vibrosyhn</tspan><tspan x="376" y="2387.9">Empire, numerous mages fled and</tspan><tspan x="376" y="2405.9">went into hiding. Iahl, who had newly</tspan><tspan x="376" y="2423.9">ascended to godhood, was called upon</tspan><tspan x="376" y="2441.9">by his followers to aid them. Seeing the</tspan><tspan x="376" y="2459.9">pain caused by the Vibrosyhn Martial</tspan><tspan x="376" y="2477.9">Court and the stop it put to progress,</tspan><tspan x="376" y="2495.9">Iahl killed the members of the Martial</tspan><tspan x="376" y="2513.9">Court and with a group of Archmages</tspan><tspan x="376" y="2531.9">in hiding established himself as god</tspan><tspan x="376" y="2549.9">king of the Vibrosyhn Empire,</tspan><tspan x="376" y="2567.9">ushering in an age of progress and</tspan><tspan x="376" y="2585.9">wealth.</tspan></text></g></g><g class="pele-node pele-period" data-id="Uprising of Jiimar • (431 BFL → 429 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="79" style="rx:var(--_r)" width="176" x="8" y="2802.5"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="2826.6">Uprising of Jiimar •</tspan><tspan x="96" y="2847.6">(431 BFL → 429</tspan><tspan x="96" y="2868.6">BFL)</tspan></text><path class="pele-edge" d="M184,2842H204M218,2842H232M204,2842H218V2842" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="2842" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="448" style="rx:var(--_r)" width="288" x="232" y="2618"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="2639.9">With the College of Ascendancy</tspan><tspan x="376" y="2657.9">growing more and more powerful, the</tspan><tspan x="376" y="2675.9">Triumvirate of Lysoov started</tspan><tspan x="376" y="2693.9">imposing more and more restrictions</tspan><tspan x="376" y="2711.9">on the magic activities of the public</tspan><tspan x="376" y="2729.9">and the development of power and the</tspan><tspan x="376" y="2747.9">arcane arts at the college. In 431 BFL</tspan><tspan x="376" y="2765.9">the arrest of several students of the</tspan><tspan x="376" y="2783.9">College lead to student protests, which</tspan><tspan x="376" y="2801.9">quickly escalated. Many faculty</tspan><tspan x="376" y="2819.9">members, in particular the twelve</tspan><tspan x="376" y="2837.9">heads of faculty - known as the twelve</tspan><tspan x="376" y="2855.9">Ancients - supported the students in</tspan><tspan x="376" y="2873.9">their protests, which resulted in the</tspan><tspan x="376" y="2891.9">Triumvirate of Lysoov being removed</tspan><tspan x="376" y="2909.9">from power by the Ancients in 429</tspan><tspan x="376" y="2927.9">BFL. The result was the establishment</tspan><tspan x="376" y="2945.9">of the Congregate of Ancients as the</tspan><tspan x="376" y="2963.9">new power of state. While the</tspan><tspan x="376" y="2981.9">Triumvirate already aimed to improve</tspan><tspan x="376" y="2999.9">the powers they wielded, the</tspan><tspan x="376" y="3017.9">Congregate of Ancients had an agenda</tspan><tspan x="376" y="3035.9">that pursued this goal far more</tspan><tspan x="376" y="3053.9">ruthlessly.</tspan></text></g></g><g class="pele-node pele-period" data-id="Seizing of the Primordial Forge and Battle of Uaynahr • (339 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="121" style="rx:var(--_r)" width="176" x="8" y="3123.5"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="3147.6">Seizing of the</tspan><tspan x="96" y="3168.6">Primordial Forge</tspan><tspan x="96" y="3189.6">and Battle of</tspan><tspan x="96" y="3210.6">Uaynahr • (339</tspan><tspan x="96" y="3231.6">BFL)</tspan></text><path class="pele-edge" d="M184,3184H204M218,3184H232M204,3184H218V3184" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="3184" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="196" style="rx:var(--_r)" width="288" x="232" y="3086"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="3107.9">As the Congregate of Ancients started</tspan><tspan x="376" y="3125.9">pursuing their goal of ultimate arcane</tspan><tspan x="376" y="3143.9">power more and more ruthlessly, they</tspan><tspan x="376" y="3161.9">started eyeing the achievements of the</tspan><tspan x="376" y="3179.9">Vibrosyhn Empire under Iahl rule more</tspan><tspan x="376" y="3197.9">and more jealously. So, eventually, the</tspan><tspan x="376" y="3215.9">seized the Primordial Forge, one of the</tspan><tspan x="376" y="3233.9">core achievements of research under</tspan><tspan x="376" y="3251.9">Iahl. This lead to the Battle of Uaynahr</tspan><tspan x="376" y="3269.9">and triggered the War of the Arcane.</tspan></text></g></g><g class="pele-node pele-period" data-id="War of the Arcane • (339 BFL → 0 AFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="58" style="rx:var(--_r)" width="176" x="8" y="3326"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="3350.1">War of the Arcane •</tspan><tspan x="96" y="3371.1">(339 BFL → 0 AFL)</tspan></text><path class="pele-edge" d="M184,3355H204M218,3355H232M204,3355H218V3355" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="3355" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="106" style="rx:var(--_r)" width="288" x="232" y="3302"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="3323.9">The War of the Arcane was a major,</tspan><tspan x="376" y="3341.9">centuries long war between the</tspan><tspan x="376" y="3359.9">Vibrosyhn Empire and the Dominion of</tspan><tspan x="376" y="3377.9">Riaaroshin, culminating in the Fall of</tspan><tspan x="376" y="3395.9">Limihn.</tspan></text></g></g><g class="pele-node pele-period" data-id="Siege of Quadiin • (38 BFL → 6 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="58" style="rx:var(--_r)" width="176" x="8" y="3506"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="3530.1">Siege of Quadiin •</tspan><tspan x="96" y="3551.1">(38 BFL → 6 BFL)</tspan></text><path class="pele-edge" d="M184,3535H204M218,3535H232M204,3535H218V3535" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="3535" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="214" style="rx:var(--_r)" width="288" x="232" y="3428"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="3449.9">The Siege of Quadiin was on of the</tspan><tspan x="376" y="3467.9">major engagements in the War of the</tspan><tspan x="376" y="3485.9">Arcane. Following a steady advance by</tspan><tspan x="376" y="3503.9">the Vibrosyhn Empire on Riaaroshin</tspan><tspan x="376" y="3521.9">positions, they eventually reached</tspan><tspan x="376" y="3539.9">Quadiin, one of the most important</tspan><tspan x="376" y="3557.9">cities in the Dominion of Riaaroshin.</tspan><tspan x="376" y="3575.9">After a prolonged siege, Riaaroshin</tspan><tspan x="376" y="3593.9">forces eventually managed to break the</tspan><tspan x="376" y="3611.9">siege and free the city but at great cost,</tspan><tspan x="376" y="3629.9">leaving them severely weakened.</tspan></text></g></g><g class="pele-node pele-period" data-id="Retaking of the Primordial Forge • (3 BFL → 3 BFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="79" style="rx:var(--_r)" width="176" x="8" y="3738.5"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="3762.6">Retaking of the</tspan><tspan x="96" y="3783.6">Primordial Forge •</tspan><tspan x="96" y="3804.6">(3 BFL → 3 BFL)</tspan></text><path class="pele-edge" d="M184,3778H204M218,3778H232M204,3778H218V3778" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="3778" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="232" style="rx:var(--_r)" width="288" x="232" y="3662"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="3683.9">After the Siege of Quadiin, the</tspan><tspan x="376" y="3701.9">Riaaroshin forces were left severly</tspan><tspan x="376" y="3719.9">weakened by the battle and a large</tspan><tspan x="376" y="3737.9">movement of troops was necessary to</tspan><tspan x="376" y="3755.9">eventually break the siege. This</tspan><tspan x="376" y="3773.9">allowed for the Vibrosyhn Empire to</tspan><tspan x="376" y="3791.9">finally retake the Primordial Forge,</tspan><tspan x="376" y="3809.9">taking away the one edge the</tspan><tspan x="376" y="3827.9">Riaaroshin had left in the war. This loss</tspan><tspan x="376" y="3845.9">eventually led the Congregate of</tspan><tspan x="376" y="3863.9">Ancients to casting The Moonstrike in</tspan><tspan x="376" y="3881.9">hopes of retaking the war.</tspan></text></g></g><g class="pele-node pele-period" data-id="The Moonstrike • (0 AFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="58" style="rx:var(--_r)" width="176" x="8" y="4055"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="4079.1">The Moonstrike • (0</tspan><tspan x="96" y="4100.1">AFL)</tspan></text><path class="pele-edge" d="M184,4084H204M218,4084H232M204,4084H218V4084" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="4084" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="340" style="rx:var(--_r)" width="288" x="232" y="3914"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="3935.9">The Moonstrike marked the</tspan><tspan x="376" y="3953.9">culmination of the War of the Arcane.</tspan><tspan x="376" y="3971.9">After decades of bloody war, the</tspan><tspan x="376" y="3989.9">Congregate of Ancients decided to end</tspan><tspan x="376" y="4007.9">the war by destroying their enemies of</tspan><tspan x="376" y="4025.9">the Vibrosyhn Empire through a ritual</tspan><tspan x="376" y="4043.9">casting, calling upon the power of the</tspan><tspan x="376" y="4061.9">moon and levelling the city of</tspan><tspan x="376" y="4079.9">Hariosylth. For this, all twelve of them</tspan><tspan x="376" y="4097.9">gathered on Mount Aossiin to perform</tspan><tspan x="376" y="4115.9">a ritual on a scale that has never before</tspan><tspan x="376" y="4133.9">been seen on Calsinah. While the</tspan><tspan x="376" y="4151.9">casting was successful and Hariosylth</tspan><tspan x="376" y="4169.9">was destroyed completely, leaving</tspan><tspan x="376" y="4187.9">nothing but a vitrified track, known as</tspan><tspan x="376" y="4205.9">the Scar of Hariosylth, behind, it</tspan><tspan x="376" y="4223.9">drained Limihn of its essence almost</tspan><tspan x="376" y="4241.9">completely, causing its subsequent fall.</tspan></text></g></g><g class="pele-node pele-period" data-id="Fall of Limihn • (0 AFL)" style="cursor: pointer;"><rect fill="var(--pele-series-7,#b279a2)" height="58" style="rx:var(--_r)" width="176" x="8" y="4352"></rect><text fill="var(--_bg)" text-anchor="middle" xml:space="preserve"><tspan x="96" y="4376.1">Fall of Limihn • (0</tspan><tspan x="96" y="4397.1">AFL)</tspan></text><path class="pele-edge" d="M184,4381H204M218,4381H232M204,4381H218V4381" fill="none" stroke="var(--_b)"></path><circle class="pele-dot" cx="204" cy="4381" fill="var(--pele-series-7,#b279a2)" r="4" stroke="var(--_bg)" stroke-width="2"></circle><g class="pele-node pele-event"><rect fill="var(--pele-series-7,#b279a2)" fill-opacity="0.16" height="214" style="rx:var(--_r)" width="288" x="232" y="4274"></rect><text font-size="14" text-anchor="middle" xml:space="preserve"><tspan x="376" y="4295.9">Following the ritual casting of The</tspan><tspan x="376" y="4313.9">Moonstrike by the Congregate of</tspan><tspan x="376" y="4331.9">Ancients and the ensuing destruction</tspan><tspan x="376" y="4349.9">Hariosylth, Limihn, the first moon of</tspan><tspan x="376" y="4367.9">Clasinah, lost its essence and began to</tspan><tspan x="376" y="4385.9">fall. The Fall of Limihn therefore marks</tspan><tspan x="376" y="4403.9">the most cataclysmic event in the</tspan><tspan x="376" y="4421.9">modern history of Calsinah, wiping out</tspan><tspan x="376" y="4439.9">most major kingdoms from before the</tspan><tspan x="376" y="4457.9">fall and forcing civilization mostly</tspan><tspan x="376" y="4475.9">underground for years to follow.</tspan></text></g></g></g><g class="pele-cluster pele-section" data-id="The Age of Darkness • (0 AFL → 212 AFL)" style="cursor: pointer;"><rect fill="var(--pele-series-8,#9d755d)" height="40" style="rx:var(--_r)" width="512" x="8" y="4508"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="4533.6">The Age of Darkness • (0 AFL → 212 AFL)</tspan></text></g><g class="pele-cluster pele-section" data-id="The Resurgency • (213 AFL → Today)" style="cursor: pointer;"><rect fill="var(--pele-series-1,#4c78a8)" height="40" style="rx:var(--_r)" width="512" x="8" y="4568"></rect><text fill="var(--_bg)" font-weight="var(--_hw)" text-anchor="middle" xml:space="preserve"><tspan x="264" y="4593.6">The Resurgency • (213 AFL → Today)</tspan></text></g></svg></div></span></p></div>

## Origins

## Development

## Major Turning Points

## Legacy

## Related Events

## Notes
