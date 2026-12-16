# Upgrading Guide

## Unreleased: PHP 8.4 and OpenSpout 5

### Requirements

- PHP 8.4 or newer.
- If you use `SpoutExtractor`, `SpoutLoader` or `SpoutIO`, install OpenSpout
  5.16 or newer:

  ```bash
  composer require openspout/openspout:^5.16
  ```

  OpenSpout 4 and 5.0-5.15 can no longer be installed alongside this library.

### If you call OpenSpout directly

OpenSpout 5 changed APIs that code extending `SpoutIO` or working with the
reader from `getReader()` may use:

- `ReaderFactory::createFromFile()` and `WriterFactory::createFromFile()` are
  gone. Instantiate `OpenSpout\Reader\XLSX\Reader` (or `ODS`, `CSV`) and the
  matching `Writer` class directly.
- `Style` is immutable: replace `$style->setFontBold()` with
  `$style = $style->withFontBold(true)`.
- `Row::fromValues($values, $style)` no longer takes a style. Use
  `Row::fromValuesWithStyle($values, $style)`.
- `$row->getCells()` is replaced by the `$row->cells` property.

## From 3.1.0 to 3.1.1

A bug fix, but it changes what your pipeline does when a source fails partway
through — so it is worth a look before you upgrade.

### Extractor failures after the first row are no longer silent

A source that threw *after* yielding at least one row had its failure discarded.
You got a partial extract that looked like a complete one: rows up to the failure,
`getFailedRows()` at 0, nothing in the dead letters, and no exception even under
`ErrorStrategy::Throw`. Sources that failed before their first row always
reported correctly.

The failure now reaches the error handling, so your configured strategy decides:

```php
// A source that yields 2 rows, then loses its connection.
$result = (new DataFlow())->from($source)->load($loader)->run();

// Before: returned normally, getFailedRows() === 0
// Now:    throws — ErrorStrategy::Throw is the default
```

**What to check.** If a pipeline of yours was quietly truncating, it will now
either throw or record a failure where it previously reported success. That is
the point of the fix, but it can surface as a newly failing job. Either handle it:

```php
->from($source->withErrorStrategy(ErrorStrategy::Skip))
```

...which keeps the extracted rows and records the failure, or let it throw and
fix the source. What you should not do is treat the new failure as a regression —
the run was already incomplete, you just could not see it.

Rows extracted before the failure are still delivered under every strategy.

## From 3.0.1 to 3.1.0

### Dead-letter retention is capped at 1,000 entries

Every failed row used to be retained in full. Each entry holds the row, the
exception, and its stack trace — roughly 13 KB — so a run with many failures grew
without bound: 25,000 failures cost around 275 MB. Retention is now capped by
default.

**Counts are unaffected.** `getFailedRows()` reports the true total, capped or
not:

```php
$result->getFailedRows();                  // 25000 — unchanged
$result->getDeadLetters()->totalCount();   // 25000
$result->getDeadLetters()->count();        // 1000  — retained entries
$result->getDeadLetters()->isTruncated();  // true
```

You are affected only if you **iterate** dead letters or `getFailures()` and
expect an entry for every failure — for example writing them all to a file or a
retry queue at the end of a run. Two options:

```php
// Keep the old behaviour, and the old memory profile with it.
(new DataFlow())->withDeadLetterLimit(null)

// Or drain failures as they happen and keep memory bounded.
(new DataFlow())
    ->withDeadLetterLimit(100)
    ->onError(fn(Throwable $e, mixed $row) => $queue->push($row));
```

The second is preferable for large runs: the callback fires for every failure,
so nothing is lost, and memory stays flat.

If you only read counts, log a sample, or inspect failures interactively, no
change is needed.

## From 3.0.0 to 3.0.1

No API changes. One thing to check if you wrap loader construction in a
`try`/`catch`.

### `SpoutLoader` reports a bad output path later

`SpoutLoader` used to open its writer in the constructor, so an unwritable or
unsupported path threw `LoaderException` from `new SpoutLoader(...)`. The writer
is now opened on the first write, so that same exception surfaces when the
pipeline runs instead.

The exception type has not changed — only where it is thrown. If you wrote:

```php
try {
    $loader = new SpoutLoader($path);   // no longer throws
} catch (LoaderException $e) {
    // ...
}
```

move the `catch` to cover `run()`, or let the pipeline's error handling take it.

This was necessary to fix dry-run mode: opening a writer creates the file on
disk, so a dry run was leaving a 0-byte file behind.

## From 2.0.x to 3.0.0

No API changes. One behavioural fix is worth knowing about before you upgrade.

### Row keys now reach your stages intact

Keys were previously re-indexed to `0, 1, 2, …` as rows moved between stages.
They are now preserved from the extractor all the way to the loader.

This is a fix, not a new feature — but if you wrote code that worked *around* the
old behaviour, check it:

- **`SpoutLoader` multi-sheet writing now works.** Keyed rows previously all
  landed in one worksheet. If you were splitting sheets manually, you can drop
  that workaround. Expect existing pipelines to start producing multiple
  worksheets where they used to produce one.
- **Closures receiving `$key` now see the original key.** If a `load()` or
  `transform()` closure used its second argument as a running counter, it will
  now receive whatever key the source produced. Keep your own counter instead.

Pipelines whose sources yield plain lists are unaffected: `0, 1, 2, …` in,
`0, 1, 2, …` out.

### Resume no longer re-loads completed rows

`resume()` previously re-executed the load stage for rows already processed
before the crash. It now skips them. If you added idempotency to a loader purely
to tolerate that, it is no longer required — though keeping it is still wise, as
delivery remains at-least-once between checkpoint intervals. See
[Checkpoint & Resume](docs/12-CHECKPOINT_RESUME.md).

## From 1.x to 2.0

### Breaking Changes

#### `DataFlow::run()` return type changed from `void` to `PipelineResult`

Previously:

```php
(new DataFlow())->from($data)->load($loader)->run();
// run() returned void
```

Now:

```php
$result = (new DataFlow())->from($data)->load($loader)->run();
// run() returns PipelineResult
```

**Impact:** Code that called `run()` without capturing the return value
continues to work unchanged. Code that type-hinted the return value as `void`
will need updating.

#### Box\Spout replaced with OpenSpout

If you extended or referenced Box\Spout classes directly:

- Replace `Box\Spout\*` imports with `OpenSpout\*`
- Replace `ReaderEntityFactory::createReaderFromFile()` with
  `ReaderFactory::createFromFile()`
- Replace `WriterEntityFactory::createWriterFromFile()` with
  `WriterFactory::createFromFile()`
- Replace `WriterEntityFactory::createRowFromArray()` with `Row::fromValues()`

### New Features (non-breaking)

All new features are opt-in and backward compatible:

```php
use Simsoft\DataFlow\DataFlow;
use Simsoft\DataFlow\Enums\ErrorStrategy;

$result = (new DataFlow())
    ->from($source)
    ->withLogger($psrLogger)                    // optional: PSR-3 logging
    ->onError(fn($e, $row, $stage) => ...)      // optional: error callback
    ->onProgress(fn($count, $ms) => ..., 100)   // optional: progress tracking
    ->transform(
        (new MyTransformer())
            ->withErrorStrategy(ErrorStrategy::Skip)  // optional: error strategy
            ->withName('my-stage')                     // optional: stage naming
    )
    ->load($loader)
    ->dryRun()                                  // optional: dry-run mode
    ->run();

// Use the result
echo $result->getProcessedRows();
echo $result->getDurationMs();
```
