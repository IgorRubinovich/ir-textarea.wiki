This algorithm mimics [range.extractContents](https://developer.mozilla.org/en-US/docs/Web/API/Range/extractContents). 

The reimplementation polyfills native [range](https://developer.mozilla.org/en-US/docs/Web/API/Range)'s lack of awareness of custom elements and shadow dom, especially when emulated/polyfilled by [Polymer](http://polymer-project.org)/[webcomponents.js](https://github.com/WebComponents/webcomponentsjs): using native extractContents will copy the shadow dom, crushing the custom element's structure and functionality and efficiently turning them into garbage.

Since extractContents is used both internally by execCommand (think about the steps needed to wrap a segment of a text node in `<b>`) and externally by developer using contenteditable (e.g. [[splitNode]]).

Return a copy of content and structure between two DOM positions, optionally deleting it from the original.

For the given document and startPos, endPos:
<img src="https://lh3.googleusercontent.com/ptmtrck3nq_oY862NICvLQ7rfpLi-IrUF3Swoks-XqSVnDoHr6NzrgYWumS344yKozTQVrnwuJWm61LSJRr8Mi_1WLHVEIuNySKfLN_Or8sxQ3uzykh-szINbaIn-YO2Td_WLNdIgP1gyNOYtatgWs2LsKkmYmfNxCUdbJHWzjRQ5JUCis1cZjLO5cbEcKRUwWpeyA6sHu831SN6dKTddfSA1WdwITp4wrhtGB6Oxc7o74HtjEcNTWu8cHclW0GbxdZSsoFV4OhxUag6M5yS2o3Od7V0aZYuC8Rfklxr70JzQikkL6EzSUirb5sxVOYrBFzWCTSaB--q007uru8mbGIQcEw2amr54vKULqFxa2brEYysqdT82k3gUEII3gIqhEutKcw4ZchgcixP3_hj-Jbns6XE75wpxvRLP7futgj-AdXvQFRB9gaVN9p-o554sdc42hK7vdbLgl4u0kBnstBA3wcXPPVyk0x26cLii6A-KTWmiG82j36rCbEg259q08hWGUkX4xLeQLrW5SYOtOutham1KAkVeNt7UDUYzMxSlAWRtqSHhxXd-fTqmrV78a9907fqEyVQufaILTQEniRTkfUBh_k=w643-h303-no">

The algoritm will run from top to bottom cloning all elements in the selection, accounting for "hanging" (incomplete block-level) selections at start and end of the provided range.
If passed the delete flag will collect appropriate nodes removing them from the from the original at the end of execution.

<img src="https://lh3.googleusercontent.com/Mk44mBvcc-DGjEQQ8vFwABMQfPUx8u8ewtAMkF2xWgTHPblmmhrzte7heJRevEP7q9ok_yR8uQX7RkmiPUB4zNav49KLVlfKeHw1Ny-ccoLro0Mp7-CyOl2B1TmWF9-Suu3qidMLfgbhJmyBn_qN4vEsuvDO-LEO8tohAaI2j6vo3-enc5NC_8pJ65yk4pwyywP4N8RJDDT4ZgbdrGEnDPRwVQ0GgokPJZyPU_Ol0V_J3dozlmpl3VzeCbhojW7HdhSKLnzs5hYho8H3_9vw_cGtk8CgRTROT3whZlcf21Klm4Gxtes59FMMn-Jzi0e_CFNdmfdwoEAabt73EmGaiMWdLvc3guRMYytbGyRTRjZCYdGptVyb2U1BTe2VpS2jhyAn6v_TKYraljpIJXNSM_m0KHorW1Usl_c4cfAIfZdw2j-Y2lR-78bLSUyKJpClS7HL7j_wkXGtURhZ3oe0CzcjL8VVfvquxLnSJsHmHTXTiKOJBwEgtL0cbimzwLEeWqAxxfBFcMq3N2D4IbDuzeN_u7zJ8IYigRA0u8Zm9yGS4lxFUfe85ZKZau9nh4MKoBJhdcpC5RS6wuOXUcfiGbq61-O0OjU=w648-h485-no">