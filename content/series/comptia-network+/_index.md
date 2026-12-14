---
title: "CompTIA Network+"
description: "The complete CompTIA Network+ (N10-009) series, in exam objective order: networking fundamentals through to troubleshooting, written as I studied."
showTableOfContents: false
showHero: true
heroStyle: "big"
imagePosition: "center"
---

{{< lead >}}
The complete CompTIA Network+ series. I went through each objective from Domain 1 to Domain 5 and wrote a post about it, roughly in that order. Each one is grounded in something real wherever I could manage it, rather than just definitions off a list.
{{< /lead >}}

If you are studying the same certification, these are meant to be read in order below. A few other posts on the site cover related networking topics but sit outside this series. You will find those in the general [Latest]({{< ref "posts" >}}) list instead.

One honest note: I am still working towards passing the exam myself, so these are a learner's study notes, not an expert's guide. They work best alongside free material like Professor Messer's course, and I keep a list of what I use on the [Resources page](/resources/). If something here is wrong, tell me.

The five domains are not weighted equally on the actual exam. Troubleshooting and the foundational concepts domain carry the most weight between them, which is roughly why this series ended up as long as it did in those two areas specifically. The chart below shows each domain's share of the N10-009 exam, as of December 2026.

{{< chart >}}
type: 'bar',
data: {
  labels: ['1.0 Networking Concepts', '2.0 Network Implementation', '3.0 Network Operations', '4.0 Network Security', '5.0 Network Troubleshooting'],
  datasets: [{
    label: '% of Exam',
    data: [23, 20, 19, 14, 24],
  }]
},
options: {
  indexAxis: 'y',
  plugins: {
    legend: {
      display: false
    }
  },
  scales: {
    x: {
      title: {
        display: true,
        text: '% of Exam'
      }
    }
  }
}
{{< /chart >}}

More series are on the way, and you will find each one on the [Series page]({{< ref "series" >}}) once it begins. Until then, good luck with your studying. I will be sitting the exam again myself, so good luck to us both.