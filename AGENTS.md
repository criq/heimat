# Heimat Library - AI Agent Documentation

> **Agent Protocol: Keep This Document Updated**
> All agents are required to update this document with any new, relevant information discovered during their work on the Heimat library. This includes changes in geographic functionality, new data sources, updated schema mappings, or newly established geographic patterns.

This document provides comprehensive technical documentation for the Heimat library, a PHP geographic and administrative data library used in the Hnutí DUHA IS application. The library handles geographic schemas, administrative divisions, population data, and integration with external data sources.

---

## Table of Contents

1. [Library Overview](#1-library-overview)
2. [Core Architecture](#2-core-architecture)
3. [Geographic Schemas](#3-geographic-schemas)
4. [Data Sources](#4-data-sources)
5. [Administrative Divisions](#5-administrative-divisions)
6. [Population Data](#6-population-data)
7. [Postal Code Management](#7-postal-code-management)
8. [Wikipedia Integration](#8-wikipedia-integration)
9. [Wikidata Integration](#9-wikidata-integration)
10. [Common Patterns](#10-common-patterns)
11. [Troubleshooting](#11-troubleshooting)
12. [Development Guidelines](#12-development-guidelines)
13. [API Reference](#13-api-reference)

---

## 1. Library Overview

### 1.1. Purpose

The Heimat library is responsible for:

- **Geographic Data Management**: Administrative divisions and geographic schemas
- **Population Data**: Population statistics and demographic information
- **Postal Code Processing**: Postal code extraction and formatting
- **External Data Integration**: Wikipedia and Wikidata integration
- **Administrative Hierarchy**: LAU1, LAU2, and NUTS3 administrative levels
- **Data Caching**: Efficient data caching and retrieval

### 1.2. Key Features

- **Administrative Divisions**: LAU1, LAU2, and NUTS3 schema support
- **Population Statistics**: Demographic data from CZSO (Czech Statistical Office)
- **Postal Code Management**: Extraction, formatting, and validation
- **Wikipedia Integration**: Article content retrieval and parsing
- **Wikidata Integration**: Structured data from Wikidata
- **Data Caching**: Long-term caching for performance
- **External APIs**: Integration with multiple data sources

### 1.3. Core Components

- **Schema**: Base geographic schema with Wikidata integration
- **LAU1**: Local Administrative Unit 1 (districts)
- **LAU2**: Local Administrative Unit 2 (municipalities)
- **NUTS3**: Nomenclature of Territorial Units for Statistics 3 (regions)
- **Data Sources**: CZSO, Wikipedia, Wikidata integrations
- **Caching**: Performance optimization with long-term caching

### 1.4. Dependencies

- **PhpSpreadsheet**: Excel file processing
- **Curl**: HTTP requests for external APIs
- **Katu Framework**: Caching, file handling, and utilities
- **Fono Library**: Postal code validation and formatting

---

## 2. Core Architecture

### 2.1. Schema Base Class (`Heimat\Schema`)

**Location**: `src/Schema.php`

Base class for all geographic schemas:

```php
abstract class Schema
{
    const CACHE_TIMEOUT = "2 weeks";

    abstract public static function getWikidataClass(): string;

    public function __construct(string $reference, ?string $name = null, ?array $data = null)
    {
        $this->reference = $reference;
        $this->name = $name;
        $this->data = $data;
    }
}
```

**Key Features**:

- **Wikidata Integration**: Automatic Wikidata data retrieval
- **Caching**: Long-term caching for performance
- **Reference Management**: Unique geographic references
- **Data Storage**: Additional data storage and retrieval

### 2.2. Administrative Divisions

#### LAU1 (Districts)

```php
class LAU1 extends \Heimat\Schema
{
    public static function getWikidataClass(): string
    {
        return "Q548611";
    }
}
```

#### LAU2 (Municipalities)

```php
class LAU2 extends \Heimat\Schema
{
    public static function getWikidataClass(): string
    {
        return "Q5153359";
    }
}
```

#### NUTS3 (Regions)

```php
class NUTS3 extends \Heimat\Schema
{
    public static function getWikidataClass(): string
    {
        return "Q38911";
    }
}
```

---

## 3. Geographic Schemas

### 3.1. Schema Base Class

#### Schema Properties

```php
// Get schema properties
$schema->getReference();        // Unique reference
$schema->getName();             // Human-readable name
$schema->getData();             // Additional data array
$schema->getWikidataReference(); // Wikidata reference
```

#### Schema Methods

```php
// Get Wikidata information
$articles = $schema->getWikidataArticles();
$title = $schema->getWikidataTitle("cs");
$articleTitle = $schema->getWikipediaArticleTitle("cs");
$contents = $schema->getWikipediaArticleContents();
```

### 3.2. Schema Hierarchy

#### Administrative Hierarchy

```
NUTS3 (Regions)
├── LAU1 (Districts)
    └── LAU2 (Municipalities)
```

#### Hierarchy Navigation

```php
// Get parent administrative unit
$lau2->getLAU1();        // Get district from municipality
$lau1->getNUTS3();       // Get region from district

// Get child administrative units
$nuts3->getLAU1s();      // Get districts in region
$lau1->getLAU2s();       // Get municipalities in district
```

### 3.3. Schema Data

#### Population Data

```php
// Get population statistics
$data = $schema->getData();
$population = $data["population"];
$populationMale = $data["populationMale"];
$populationFemale = $data["populationFemale"];
```

#### Additional Data

```php
// Get additional schema data
$data = $schema->getData();
$nuts3 = $data["nuts3"];        // NUTS3 reference
$lau1 = $data["lau1"];           // LAU1 reference
```

---

## 4. Data Sources

### 4.1. CZSO Integration

#### Population Data Source

```php
class CZSO\Population
{
    public static function getTableUrlByTitle(string $title, ?int $year = null): ?string
    {
        // Get CZSO table URL for population data
    }
}
```

#### Data Retrieval

```php
// Get population data from CZSO
$url = \Heimat\Sources\CZSO\Population::getTableUrlByTitle(
    "Počet obyvatel v obcích České republiky",
    $year
);

// Process Excel file
$file = \Katu\Files\File::createTemporaryFromURL($url, "xlsx");
$xls = \PhpOffice\PhpSpreadsheet\IOFactory::load($file);
$worksheet = $xls->getSheet(0);
$array = $worksheet->toArray();
```

### 4.2. Wikipedia Integration

#### Article Retrieval

```php
class Wikipedia\Article
{
    public static function getContents(string $title): ?string
    {
        // Get Wikipedia article contents
    }

    public static function getQueryResult(string $query): array
    {
        // Query Wikipedia API
    }
}
```

#### Article Processing

```php
// Get Wikipedia article
$contents = $schema->getWikipediaArticleContents();

// Extract specific information
$mayor = $schema->getWikipediaMayor();
$postalCodes = $schema->getWikipediaPostalCodes();
```

### 4.3. Wikidata Integration

#### Wikidata API

```php
class Wikidata\Article
{
    public static function getJSON(string $title): TJSON
    {
        // Get Wikidata JSON data
    }

    public static function getSearchResult(string $query): array
    {
        // Search Wikidata
    }
}
```

#### Wikidata Data Processing

```php
// Get Wikidata data
$json = $schema->getWikidataArticleJSON();
$title = $schema->getWikidataTitle("cs");

// Extract specific claims
$postalCodes = $schema->getWikidataPostalCodes();
$emailAddresses = $schema->getEmailAddresses();
$urls = $schema->getUrls();
```

---

## 5. Administrative Divisions

### 5.1. LAU1 (Districts)

#### LAU1 Schema

```php
class LAU1 extends \Heimat\Schema
{
    public static function getList(?int $year = null): array
    {
        // Get list of all LAU1 districts
    }

    public function getNUTS3(): ?NUTS3
    {
        // Get parent NUTS3 region
    }
}
```

#### LAU1 Usage

```php
// Get all LAU1 districts
$lau1s = LAU1::getList(2023);

// Get specific LAU1
$lau1 = new LAU1("CZ0313", "České Budějovice");
$nuts3 = $lau1->getNUTS3();
```

### 5.2. LAU2 (Municipalities)

#### LAU2 Schema

```php
class LAU2 extends \Heimat\Schema
{
    public static function getList(?int $year = null): array
    {
        // Get list of all LAU2 municipalities
    }

    public function getLAU1(): ?LAU1
    {
        // Get parent LAU1 district
    }
}
```

#### LAU2 Usage

```php
// Get all LAU2 municipalities
$lau2s = LAU2::getList(2023);

// Get specific LAU2
$lau2 = new LAU2("CZ0313", "České Budějovice");
$lau1 = $lau2->getLAU1();
```

### 5.3. NUTS3 (Regions)

#### NUTS3 Schema

```php
class NUTS3 extends \Heimat\Schema
{
    public static function getList(?int $year = null): array
    {
        // Get list of all NUTS3 regions
    }
}
```

#### NUTS3 Usage

```php
// Get all NUTS3 regions
$nuts3s = NUTS3::getList(2023);

// Get specific NUTS3
$nuts3 = new NUTS3("CZ031", "Jihočeský kraj");
```

---

## 6. Population Data

### 6.1. Population Statistics

#### Population Data Structure

```php
// Population data structure
$data = [
    "population" => 100000,        // Total population
    "populationMale" => 50000,      // Male population
    "populationFemale" => 50000,    // Female population
];
```

#### Population Data Retrieval

```php
// Get population data
$schema = new LAU2("CZ0313", "České Budějovice");
$data = $schema->getData();
$population = $data["population"];
$malePopulation = $data["populationMale"];
$femalePopulation = $data["populationFemale"];
```

### 6.2. Data Processing

#### Excel File Processing

```php
// Process CZSO Excel files
$file = \Katu\Files\File::createTemporaryFromURL($url, "xlsx");
$xls = \PhpOffice\PhpSpreadsheet\IOFactory::load($file);
$worksheet = $xls->getSheet(0);
$array = $worksheet->toArray();

// Filter and process data
$array = array_values(array_filter($array, function ($i) {
    return preg_match("/^CZ[0-9A-Z]{4}$/", $i[0]);
}));
```

---

## 7. Postal Code Management

### 7.1. Postal Code Extraction

#### Postal Code Processing

```php
class LAU2
{
    public static function extractPostalCodes(string $value): array
    {
        // Extract postal codes from text
    }

    public static function getFormattedPostalCode(string $value): string
    {
        // Format postal code
    }

    public static function getPlainPostalCode(string $value): int
    {
        // Get plain postal code number
    }
}
```

#### Postal Code Usage

```php
// Extract postal codes from text
$postalCodes = LAU2::extractPostalCodes("123 45, 678 90");

// Format postal codes
$formatted = LAU2::getFormattedPostalCode("12345");
$plain = LAU2::getPlainPostalCode("123 45");
```

### 7.2. Postal Code Sources

#### Multiple Sources

```php
// Get postal codes from different sources
$wikidataCodes = $schema->getWikidataPostalCodes();
$wikipediaCodes = $schema->getWikipediaPostalCodes();
$allCodes = $schema->getPostalCodes();
```

#### Postal Code Validation

```php
// Use Fono library for validation
$postalCode = new \Fono\Countries\CZ\PostalCode($value);
$formatted = $postalCode->getFormatted();
$plain = $postalCode->getPlain();
```

---

## 8. Wikipedia Integration

### 8.1. Wikipedia API

#### Article Retrieval

```php
class Wikipedia\Article
{
    public static function getContents(string $title): ?string
    {
        // Get Wikipedia article contents
    }

    public static function getQueryResult(string $query): array
    {
        // Query Wikipedia API
    }
}
```

#### Article Processing

```php
// Get Wikipedia article
$contents = $schema->getWikipediaArticleContents();

// Extract specific information
$mayor = $schema->getWikipediaMayor();
$postalCodes = $schema->getWikipediaPostalCodes();
```

### 8.2. Wikipedia Data Extraction

#### Mayor Information

```php
public function getWikipediaMayor(): ?\Heimat\Sources\Wikipedia\Mayor
{
    if (preg_match("/\|\s*(?<role>starosta|starostka|primátor|primátorka)\s*=\s*(?<name>.+)/u", $this->getWikipediaArticleContents(), $match)) {
        return new \Heimat\Sources\Wikipedia\Mayor($match["role"], \Heimat\Sources\Wikipedia\Mayor::getNameFromSource($match["name"]));
    }

    return null;
}
```

#### Postal Code Extraction

```php
public function getWikipediaPostalCodes(): array
{
    $postalCodes = new TArray;
    if (preg_match("/\|\s*PSČ\s*=\s*(?<postalCodes>.+)/", $this->getWikipediaArticleContents(), $match)) {
        $postalCodes->append(static::extractPostalCodes($match["postalCodes"]));
    }

    return static::getUniqueFormattedPostalCodes($postalCodes->getArray());
}
```

---

## 9. Wikidata Integration

### 9.1. Wikidata API

#### JSON Data Retrieval

```php
class Wikidata\Article
{
    public static function getJSON(string $title): TJSON
    {
        // Get Wikidata JSON data
    }

    public static function getSearchResult(string $query): array
    {
        // Search Wikidata
    }
}
```

#### Wikidata Data Processing

```php
// Get Wikidata data
$json = $schema->getWikidataArticleJSON();
$title = $schema->getWikidataTitle("cs");

// Extract specific claims
$postalCodes = $schema->getWikidataPostalCodes();
$emailAddresses = $schema->getEmailAddresses();
$urls = $schema->getUrls();
```

### 9.2. Wikidata Claims

#### Claim Processing

```php
// Process Wikidata claims
$claims = $json->getArray()["claims"];

// Extract specific claim types
$postalCodeClaims = $claims["P281"] ?? [];
$emailClaims = $claims["P968"] ?? [];
$urlClaims = $claims["P856"] ?? [];
```

#### Administrative Hierarchy

```php
// Get administrative hierarchy from Wikidata
$parentClaims = $json->getArray()["claims"]["P131"] ?? [];
$nuts3Claims = $json->getArray()["claims"]["P605"] ?? [];
$lau1Claims = $json->getArray()["claims"]["P782"] ?? [];
```

---

## 10. Common Patterns

### 10.1. Schema Creation

```php
// Create schema with reference and name
$schema = new LAU2("CZ0313", "České Budějovice");

// Create schema with additional data
$schema = new LAU2("CZ0313", "České Budějovice", [
    "population" => 100000,
    "lau1" => "CZ0313"
]);
```

### 10.2. Data Retrieval

```php
// Get schema data
$reference = $schema->getReference();
$name = $schema->getName();
$data = $schema->getData();

// Get Wikidata information
$wikidataTitle = $schema->getWikidataTitle("cs");
$wikipediaTitle = $schema->getWikipediaArticleTitle("cs");
```

### 10.3. Administrative Hierarchy

```php
// Navigate administrative hierarchy
$lau2 = new LAU2("CZ0313", "České Budějovice");
$lau1 = $lau2->getLAU1();
$nuts3 = $lau1->getNUTS3();
```

### 10.4. Postal Code Processing

```php
// Extract and format postal codes
$postalCodes = LAU2::extractPostalCodes("123 45, 678 90");
$formatted = LAU2::getFormattedPostalCode("12345");
$unique = LAU2::getUniqueFormattedPostalCodes($postalCodes);
```

---

## 11. Troubleshooting

### 11.1. Common Issues

#### Data Retrieval Failures

- Check CZSO data availability
- Verify Wikidata article existence
- Validate Wikipedia article titles
- Check cache expiration

#### Postal Code Issues

- Validate postal code format
- Check Fono library integration
- Verify postal code extraction patterns
- Handle range processing

#### Administrative Hierarchy Issues

- Verify Wikidata claims
- Check administrative unit relationships
- Handle missing parent units
- Validate reference formats

### 11.2. Debugging

#### Schema Information

```php
// Get schema details
$schema = new LAU2("CZ0313", "České Budějovice");
echo "Reference: " . $schema->getReference();
echo "Name: " . $schema->getName();
echo "Data: " . json_encode($schema->getData());
```

#### Wikidata Debugging

```php
// Check Wikidata data
$json = $schema->getWikidataArticleJSON();
$title = $schema->getWikidataTitle("cs");
echo "Wikidata Title: " . $title;
echo "Wikidata JSON: " . $json->getString();
```

#### Postal Code Debugging

```php
// Check postal codes
$postalCodes = $schema->getPostalCodes();
echo "Postal Codes: " . implode(", ", $postalCodes);
```

---

## 12. Development Guidelines

### 12.1. Schema Development

**Requirements**:

- Implement `getWikidataClass()` method
- Handle data retrieval and caching
- Implement administrative hierarchy navigation
- Handle external API integration

### 12.2. Data Source Integration

**Best Practices**:

- Implement proper caching
- Handle API rate limiting
- Implement error handling
- Use appropriate timeouts

### 12.3. Postal Code Processing

**Guidelines**:

- Use Fono library for validation
- Handle range processing
- Implement proper formatting
- Handle edge cases

### 12.4. Performance Optimization

**Optimization Strategies**:

- Use long-term caching
- Implement memory caching
- Optimize API calls
- Handle large datasets efficiently

---

## 13. API Reference

### 13.1. Schema Base Class

```php
abstract class Schema
{
    // Constructor
    public function __construct(string $reference, ?string $name = null, ?array $data = null);

    // Properties
    public function getReference(): string;
    public function getName($lookup = false): ?string;
    public function getData(): ?array;

    // Wikidata integration
    abstract public static function getWikidataClass(): string;
    public function getWikidataReference(): string;
    public function getWikidataArticles(): ?array;
    public function getWikidataArticleTitle(): ?string;
    public function getWikidataArticleJSON(): ?TJSON;
    public function getWikidataTitle(?string $languageCode = "cs"): ?string;

    // Wikipedia integration
    public function getWikipediaArticleTitle(?string $languageCode = "cs"): ?string;
    public function getWikipediaArticleContents();
}
```

### 13.2. LAU1 Class

```php
class LAU1 extends Schema
{
    // Static methods
    public static function getList(?int $year = null): array;
    public static function getWikidataClass(): string;

    // Instance methods
    public function getNUTS3(): ?NUTS3;
}
```

### 13.3. LAU2 Class

```php
class LAU2 extends Schema
{
    // Static methods
    public static function getList(?int $year = null): array;
    public static function getWikidataClass(): string;
    public static function getPlainPostalCode(string $value): int;
    public static function getFormattedPostalCode(string $value): string;
    public static function getUniqueFormattedPostalCodes(array $value): array;
    public static function extractPostalCodes(string $value): array;

    // Instance methods
    public function getLAU1(): ?LAU1;
    public function getWikidataReference(): string;
    public function getWikidataPostalCodes(): array;
    public function getWikipediaPostalCodes(): array;
    public function getPostalCodes(): array;
    public function getEmailAddresses(): array;
    public function getUrls(): array;
    public function getWikipediaMayor(): ?\Heimat\Sources\Wikipedia\Mayor;
}
```

### 13.4. NUTS3 Class

```php
class NUTS3 extends Schema
{
    // Static methods
    public static function getList(?int $year = null): array;
    public static function getWikidataClass(): string;
}
```

### 13.5. Data Source Classes

```php
class Wikipedia\Article
{
    public static function getQueryResult(string $query): array;
    public static function getContents(string $title): ?string;
}

class Wikidata\Article
{
    public static function getSearchResult(string $query): array;
    public static function getJSON(string $title): TJSON;
}
```

### 13.6. Usage Examples

```php
// Create schema
$lau2 = new LAU2("CZ0313", "České Budějovice");

// Get administrative hierarchy
$lau1 = $lau2->getLAU1();
$nuts3 = $lau1->getNUTS3();

// Get postal codes
$postalCodes = $lau2->getPostalCodes();

// Get Wikidata information
$title = $lau2->getWikidataTitle("cs");
$json = $lau2->getWikidataArticleJSON();

// Get Wikipedia information
$contents = $lau2->getWikipediaArticleContents();
$mayor = $lau2->getWikipediaMayor();
```

This comprehensive documentation covers the Heimat library, providing AI agents with detailed information about geographic schemas, administrative divisions, population data, postal code management, and external data source integration.
