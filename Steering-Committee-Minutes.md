# MapLibre Meeting: Oct 13th, 2021 Agenda & Notes

### MapLibre GL JS Technical Questions

1.  [HarelM] Allow-overlap: <https://github.com/maplibre/maplibre-gl-js/pull/347>

     * Add it to maplibre-gl-js and document where it is supported, open a ticket in other repositories

3.  [HarelM] FlatGeobuff support <https://github.com/maplibre/maplibre-gl-js/issues/468>

     * Same as above

5.  [HarelM] How much time do we want to keep a PR open without a response? - for example 85 pitch PR.

     * Let's set up a bot - after 2 month of inactivity notice, after 1 month of no reply - automatically closing

7.  [HarelM] Maptiler API Key for maplibre benchmark tests - can we use?

     * <https://github.com/maplibre/maplibre-gl-js/issues/198> 

9.  [HarelM] Maplibre-gl-js 2.0 version status - 3D - representatives didn't show up, we'll probably release 2.0 without it, final tests are needed.

10. addProtocol() discussed - https://github.com/maplibre/maplibre-gl-js/pull/30 - as a possible solution for people who need to handle "custom://" protocol in the version 2.0+. Also need to document on-the-fly URL modification, e.g. to add a license key.

### MapLibre Native Technical Questions

1.  [Joxit] CR required (android): https://github.com/maplibre/maplibre-gl-native/pull/160

### Organizational Questions

1.  [Yuri] funds distribution. Current balance $5,347.57

    *  Decided that Yuri will make a list of people to receive funds, and it will be voted on (online) by the board
    *  A proposal will include larger grants for Oliver & Harel for their significant contributions. Others will also receive smaller grants.
    *  Anyone on the steering committee can nominate someone else for a grant
    *  We do not have a steady cash flow, so only grants are possible at this time

2.  [HarelM] suggest to PRs open at mapbox repos to send their code to our repos - is this possible legally?

    * We shouldn't comment on such PRs at Mapbox repo
    * We may want to create issues referencing the contributing user name for notification to ask them to license their work under Apache license as well.