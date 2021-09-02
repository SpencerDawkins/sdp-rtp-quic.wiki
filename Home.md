# Welcome to the sdp-rtp-quic wiki!

This is pretty darned basic, for now - I'm just using it to keep track of questions that need to be answered as we move forward on RTP/QUIC specifications.

   * define framing for RTP in QUIC (suggested answer: this should go in another specification)
   * Whether to support QUIC streams, QUIC datagrams, or both (suggested answer: if you're happy with QUIC streams, you may be using HTTP/3 instead of SDP anyway, so only QUIC datagrams)
   * Whether to support RTP/RTCP multiplexing (suggested answer: yes, if the alternative is two QUIC connections, one for each protocol)
   * Whether to support multiple RTP media in a single QUIC connection (suggested answer: I THINK this works, just need to make sure whether it requires bundling)
   * Whether to support ICE and NAT traversal (suggested answer: Let's not address this now. If we absolutely have to do ICE and NAT traversal in order for RTP over QUIC to be useful, that part of the specification needs to go into a separate document, and it needs to target the QUIC working group, because it's an extension to core QUIC Path Validation - see Section 8.2 of {{RFC9000}}. If we have to specify ICE and ICE-lite in the current document, that's not a recipe for success)


