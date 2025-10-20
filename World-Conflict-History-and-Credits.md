The inspiration for this game came from [Compact Conflict](https://github.com/krajzeg/compact-conflict), which was created by [Jakub Wasilewski](https://wasyl.eu/) for [JS13k 2014](http://js13kgames.com/). It was less than 13K minified and zipped. 

[Barry Becker](http://barrybecker4.org) then ported it to Google App Script and Firebase. He made it distributed and added multiplayer lobbies. Since he prioritized maintainability rather than compactness, he renamed it to “World Conflict”. The [GAS version](https://github.com/barrybecker4/world-conflict) worked, but was slow, required a gmail, and gave scary warnings about reading your drive data in order to play.

That’s why Barry started over in this new repo using svelte-kit, typescript, websockets, and a Cloudflare backend. It’s much faster and more scalable now. It continues to evolve. Submit bugs and feature requests as [issues](https://github.com/barrybecker4/svelte-world-conflict/issues) if you have them.
