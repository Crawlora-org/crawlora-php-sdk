# Recipes

Practical snippets for common tasks with the Crawlora PHP SDK. See
[`operations.md`](operations.md) for the full operation reference.

## Configure once, reuse

```php
use Crawlora\Client;

$client = new Client([
    'apiKey' => getenv('CRAWLORA_API_KEY') ?: '',
    'timeout' => 20.0,
    'retries' => 2,
]);
```

## Search and iterate results

```php
$result = $client->bing->search(['q' => 'web scraping', 'page' => 1]);
foreach ($result['data'] as $hit) {
    printf("%s — %s\n", $hit['title'] ?? '', $hit['url'] ?? '');
}
```

## Reddit and Brand

Newer platforms are grouped like every other endpoint:

```php
$posts = $client->reddit->search(['q' => 'php', 'subreddit' => 'programming']);
$postWithMetrics = $client->reddit->post(['id' => '1v8hy3q', 'include_metrics' => true]);
$commentsWithMetrics = $client->reddit->comments(['id' => '1v8hy3q', 'include_metrics' => true, 'limit' => 25]);
$brand = $client->brand->retrieve(['domain' => 'stripe.com']);
```

Omit `include_metrics` for the 1-credit feed mode. Set it to `true` for the
3-credit anonymous HTML mode with public post and comment engagement metrics.

## Formula 1, BoardGameGeek, and Cricbuzz

The 1.51.0 contract adds these public platform groups. The full generated
reference is in [`operations.md`](operations.md).

```php
$seasons = $client->request('formula1-seasons', []);
$taxonomy = $client->request('boardgamegeek-taxonomy', []);
$navigation = $client->request('cricbuzz-navigation', []);
```

## Epic Games, Hearthstone, NHL, and Serebii

The contract now includes free-game promotions, card filters, NHL season discovery,
and Pokémon GO event listings. See [`operations.md`](operations.md) for the full
operation reference.

```php
$promotions = $client->request('epicgames-free-promotions', []);
$filters = $client->request('hearthstone-filters', []);
$seasons = $client->request('nhl-seasons', []);
$events = $client->request('serebii-pokemongo-events', ['category' => 'events.shtml']);
```

## NBA and HLTV

Use the new basketball catalog/standings endpoints alongside competitive Counter-Strike rankings.

```php
$enums = $client->request('nba-enums', []);
$standings = $client->request('nba-standings', []);
$rankings = $client->request('hltv-rankings', []);
```

## Company Job Searches

Search public job listings directly from employer career sites:

```php
$amazon = $client->amazonJobs->search(['q' => 'software engineer', 'country' => 'US']);
$apple = $client->appleJobs->search(['q' => 'machine learning', 'location' => 'United States']);
$google = $client->googleJobs->search(['q' => 'data scientist', 'location' => 'Singapore']);
$meta = $client->metaJobs->search(['q' => 'product manager', 'is_remote_only' => true]);
$tesla = $client->teslaJobs->list_(['query' => 'manufacturing', 'location' => 'Texas']);
```

## Threads Public Lookups

```php
$profile = $client->threads->profile(['username' => 'zuck']);
$post = $client->threads->post(['username' => 'zuck', 'code' => 'DakyAavlKLZ']);
$results = $client->threads->search(['q' => 'openai']);
$posts = $client->threads->profilePosts(['username' => 'zuck']);
$replies = $client->threads->postReplies(['username' => 'zuck', 'code' => 'DakyAavlKLZ']);
```

## Box Office Mojo Dataset

Search theatrical box-office records, fetch one title, and facet the same filter set.

```php
$titles = $client->datasets->boxofficemojoSearch(['q' => 'avatar', 'sort' => 'worldwide_desc']);
$avatar = $client->datasets->boxofficemojoItem(['title_id' => 'tt0499549']);
$years = $client->datasets->boxofficemojoFacets(['facet' => 'years_active', 'gross_band' => 'over_1b']);
```

## Software, Reviews, And Market Datasets

Build a Chrome extension competitive-intelligence view without downloading the
whole catalog: create a high-adoption shortlist, load chart-ready market
metrics, watch movers, and audit permission changes or one item's history.

```php
$extensions = $client->datasets->chromeExtensionsSearch(['q' => 'productivity', 'min_users' => 10000, 'sort' => 'users_desc', 'page_size' => 20]);
$metrics = $client->datasets->chromeExtensionsMetrics(['days' => 30, 'limit' => 10]);
$movers = $client->datasets->chromeExtensionsTrending(['item_type' => 'extension', 'page_size' => 20]);
$permissionChanges = $client->datasets->chromeExtensionsChanges(['change_type' => 'permissions', 'limit' => 25]);
$history = $client->datasets->chromeExtensionsHistory(['id' => 'fjgncogppolhfdpijihbpfmeohpaadpc', 'limit' => 90]);

$cities = $client->datasets->numbeoCitiesSearch(['country' => 'Portugal', 'sort' => 'quality_of_life_desc']);
$software = $client->capterra->search(['q' => 'project management']);
$games = $client->metacritic->browse(['type' => 'game', 'sort' => 'score']);
```

## Airbnb Host Profiles

Look up a public Airbnb host, then page through their listings and guest reviews.

```php
$host = $client->airbnb->host(['id' => '65056940']);
$listings = $client->airbnb->hostListings(['id' => '65056940', 'page' => 1]);
$reviews = $client->airbnb->hostReviews(['id' => '65056940', 'page' => 1]);
```

## Walk every page

```php
foreach ($client->paginateItems('airbnb-room-reviews', ['id' => 'r1']) as $review) {
    echo $review['comments'] ?? '', "\n";
}
```

Bound the work with `max_pages`:

```php
$client->paginate('airbnb-search', ['location' => 'Lisbon'], ['max_pages' => 5]);
```

## Cursor pagination

```php
$pages = $client->paginate('producthunt-leaderboard', [], [
    'cursor_param' => 'cursor',
    'next_cursor' => fn ($resp) => $resp['next'] ?? null,
    'max_pages' => 10,
]);
foreach ($pages as $page) {
    // ...
}
```

## Plain-text endpoints

```php
$transcript = $client->request('youtube-transcript', ['id' => 'dQw4w9WgXcQ'], [
    'response_type' => 'text',
]);
```

## Streaming a large body

```php
$stream = $client->request('bing-search', ['q' => 'x'], ['response_type' => 'stream']);
while (!feof($stream)) {
    echo fread($stream, 8192);
}
fclose($stream);
```

## Tracing requests

```php
$client = new Client([
    'apiKey' => '...',
    'requestId' => true,
    'beforeRequest' => function (array &$ctx) {
        error_log("{$ctx['method']} {$ctx['url']}");
    },
]);
```

## Handling errors

```php
use Crawlora\Exception\ClientError;
use Crawlora\Exception\ServerError;
use Crawlora\Exception\NetworkError;

try {
    $client->amazon->product(['asin' => 'B000', 'language' => 'en_US']);
} catch (ClientError $e) {
    // 4xx — bad request, auth, quota, etc.
    fwrite(STDERR, "rejected ({$e->status}): {$e->getMessage()}\n");
} catch (ServerError $e) {
    // 5xx — retry later
} catch (NetworkError $e) {
    // transport failure / timeout
}
```

## Custom retry policy

```php
$client = new Client([
    'apiKey' => '...',
    'retries' => 5,
    'retryPredicate' => fn (int $status, ?Throwable $e) => $status === 429 || $status >= 500,
]);
```

## Idempotent writes

```php
$client = new Client(['apiKey' => '...', 'idempotencyKeys' => true]);
// POST/PATCH operations get a generated Idempotency-Key header automatically.
```

## Ticketmaster, MLB, And Target

```php
$events = $client->request('ticketmaster-search-events', ['keyword' => 'jazz', 'page' => 1]);
$schedule = $client->request('mlb-schedule', ['date' => '2026-08-01']);
$filters = $client->request('target-filter-options', ['category_id' => '5xt1a']);
```

## TrustMRR Verified Startup Revenues

Browse verified startup revenues and the acquisition marketplace on TrustMRR: the marketplace snapshot, the revenue leaderboard, startup detail, and categories.

```php
$deals = $client->trustMrr->trustmrrMarketplace();
$board = $client->trustMrr->trustmrrLeaderboard(['metric' => 'mrr']);
$startup = $client->trustMrr->trustmrrStartup(['slug' => 'stan']);
$cats = $client->trustMrr->trustmrrCategories();
$saas = $client->trustMrr->trustmrrCategory(['slug' => 'saas']);
```

## Etsy

```php
$results = $client->etsy->search(['q' => 'handmade mug']);
$listing = $client->etsy->listing(['id' => '4474501681']);
$shop = $client->etsy->shop(['id' => 'gaguatelier']);
```

## Twitch And SoundCloud

```php
$channel = $client->twitch->channel(['login' => 'caedrel']);
$streams = $client->twitch->streams(['game' => 'league-of-legends', 'limit' => 20]);
$track = $client->soundCloud->soundcloudTrack(['url' => 'https://soundcloud.com/artist/track-name']);
```

## Recipe Search in v1.53.0

Search AllRecipes through the generated client; the full endpoint contract is in [`operations.md`](operations.md).

```php
$recipes = $client->request('allrecipes-search', ['q' => 'vegetarian pasta']);
```

## Racing, Golf, and Tennis in v1.53.0

The current contract includes NASCAR race schedules, PGA Tour player records, MotoGP riders, and WTA player and tournament data. See [`operations.md`](operations.md) for every operation.

```php
$tracks = $client->request('nascar-tracks', []);
$players = $client->request('wta-player-search', ['q' => 'Iga Swiatek']);
```


## Additional Platform Catalogs

Yahoo Flea catalog relation lookup:

```php
$related = $client->request("yahooflea-catalog-related-catalogs", ["catalog_id" => "catalog-id"]);
```


```php
$arenaClub = $client->request('arenaclub-auction-wins', []);
$refurbished = $client->request('backmarket-categories', ['market' => 'us']);
$beckett = $client->request('beckett-pop-report-card', ['master_item_id' => 12345, 'grade_value' => '10']);
$bunjang = $client->request('bunjang-categories', []);
$cardTrader = $client->request('cardtrader-blueprint', ['id' => 123, 'game' => 'magic']);
$collectr = $client->request('collectr-filters', ['kind' => 'categories']);
$dlsite = $client->request('dlsite-genres', ['site' => 'maniax']);
$kream = $client->request('kream-brand-products', ['slug' => 'brand-slug']);
$vividSeats = $client->request('vividseats-categories', ['category_id' => '2']);
$auctions = $client->request('yahooauctions-categories', []);
$flea = $client->request('yahooflea-barter-fan-favorites', ['q' => 'cards']);
$yuyutei = $client->request('yuyutei-card', ['game' => 'ws', 'set' => 'set-id', 'card_id' => 'card-id']);
```

```php
$crunchbase = $client->request('crunchbase-filters', []);
$hackernews = $client->request('hackernews-maxitem', []);
$kworb = $client->request('kworb-radio', []);
$linkme = $client->request('linkme-page', []);
$pillar = $client->request('pillar-page', []);
$stan = $client->request('stan-page', []);
$steamcharts = $client->request('steamcharts-search', ['q' => 'dota 2']);
$taplink = $client->request('taplink-page', []);
$tcdb = $client->request('tcdb-card-of-the-day', []);
```
