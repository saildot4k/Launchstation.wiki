<!-- LAUNCHSTATION-WIKI-SYNC source=docs-site/content/mmce.html sha256=12fa5f24bef9d6cb8c127060ae1a3a90528477c80ced958a918158963f9b376b -->

<h1>MMCE</h1><p class="lead">Browse MMCE SD storage, manage files and launch supported applications and games.</p>
<h2 id="browse">Browsing</h2><p>MMCE devices are represented through the device layer and can be opened on demand. The code does not reduce all MMCE use to one hard-coded slot; active device/card state is tracked explicitly.</p>
<h2 id="neutrino">Neutrino</h2><p>Neutrino has a dedicated <code>mmce</code> backend. Launchstation can also discover a complete <code>/neutrino/</code> install on the game device or on either memory-card slot.</p>
<h2 id="game-id">Neutrino Game ID VMC selection</h2><p>Launchstation loads MMCE on demand when launching supported Neutrino games and requests the Game ID VMC on responding adapters. MX4SIO exclusions and the emulated memory-card slot holding Neutrino follow R3Z 4.80. See <a href="neutrino#game-id">Neutrino Game ID handling</a>.</p>
