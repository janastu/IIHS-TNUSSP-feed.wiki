# Newsrack training and support

### Ah! it's criptic

I have fixed the issue. i would like to explain the error so that if you encounter in future you will know to debug. 
    [File <span class="filename">tnussp_robinrE:</span> Line Number: <span class="linenum">12</span>]: ERROR: Encountered token <b>with</b><br>[File <span class="filename">tnussp_robinrE:</span> Line Number: <span class="linenum">13</span>]: A concept has to be defined as: <b>&lt;concept&gt; = keyword1, keyword2, .. , keywordn</b><br>ERROR parsing file <span class="filename">tnussp_robinrE</span>: java.lang.ArrayStoreException<br>


 ERROR: Encountered token <b>with</b> 
looks like newsrack doesn't like the phrase you have added in your category containing the word "with" i removed and it works now. 

Like i said earlier, Please have a look at the user guide, and i would like to quote a particular example for this situation,

6.1 Proximity operator (~n)
Sometimes, two words/phrases you want to match might occur in different combinations. For example, interlinking of rivers can occur in text in the following forms: "river linking", "linking rivers", "linking of rivers", "linking of many rivers", "river inter-linking", "interlinking of rivers", and possibly a few others. One way to do this is to define a concept that anticipates all these different phrase forms and records them in a single concept as follows:
define concepts
  <interlinking> = river linking, linking rivers, linking of rivers,
                   river interlinking, interlinking of rivers
end
def topic Interlinking = filter {rss.feeds} with interlinking
While this will work, this is both cumbersome and might not necessarily capture everything. Another way to handle this situation is to use the proximity operator. For example, consider the following example:
def concepts
  <river> = river
  <interlinking> = interlinking, linking
end
def topic Interlinking = filter {rss.feeds} with (river ~2 interlinking)
The filtering rule: river ~2 interlinking will trigger whenever the concepts river and interlinking are separated by at most two words. This is more robust.
One more example. Consider the concepts:
<president> = president, "mr."
<obama> = obama, obaama
With these concepts, the filtering rule (president ~1 obama) tries to match concepts president and obama separated by at most 1 word. So, this will match "President Barack Obama" as well as "Mr. Obama" as well as "Mr. Barack Hussein Obaama".
So, more generally, the filtering rule a ~N b will look for concepts 'a' and 'b' in text separated by at most N words.


    [File <span class="filename">tnussp_robinr:</span> Line Number: <span class="linenum">94</span>]: Did not find any CPT     with name <b>public-health</b>. Did you (a) forget to define what the CPT is (b) forget to import the collection where it is defined (c) mis-spell the name?<br>ERROR parsing file <span class="filename">tnussp_robinr</span>: java.lang.NullPointerException<br>

So, let's break it up to simplify, all we need is
1. Line Number: <span class="linenum">94</span>: ignore the tags it's just line number 94
2. > This is the Essence! - CPT means Concepts
    Did not find any CPT     with name <b>public-health</b>. Did you (a) forget to define what the CPT is (b) forget to import the collection where it is defined (c) mis-spell the name?

It's most probable that there is a typo or formatting issue. 

More interesting examples can be found at:
http://newsrack.in/help/user-guide#examples

Reference:
https://docs.google.com/document/d/1QtK3C5P4s9ImV_T2J1XAfztIcfeUgbGcKHTJRNpn_qs/edit 