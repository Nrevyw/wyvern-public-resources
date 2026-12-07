# Index Library
This directory contains files relevant to Wyvern's Hyperspectral Index Library. Currently, the extent of this library
is a single `json` file containing all of our indices. This may grow in the future

## Why Another Index Library?
It can be difficult to sift through the endless list of hyperspectral and multispectral indices to find ones that
are relevant/have matching bands to our satellites. We want folks who are interested in using our data to be able
to instantly find relevant indices to apply to our hyperspectral images.

Having our own index library simplifies this, and allows us to continually expand and update the library as more
resources, papers, and indices come out.

## How do I use this?
Right now, this file will be used as the input data for our Knowledge Centre. Please go to
[knowledge.wyvern.space/hyperspectral_library](https://knowledge.wyvern.space/hyperspectral_library) to access
and search these indices. 

[!NOTE]
> As of September 2025, we are in the process of releasing a new version of the Knowledge Centre. This page currently
> does not exist, but will be coming soon.

## How to Contribute
We welcome all contributions from the community! Feel free to create a PR, adding your indices to the
`wyvern_index_library.json`.  Be sure to include additional information:
- Relevant bands, within 10nm of a Dragonette band. Please use [our product guide](https://guide.wyvern.space/data-product-guide/product-specifications/spectral-bands)
for more information on our bands.
- Relevant papers and resources to include with the index. We will only include indices that have relevant
scientific papers attached to them.

### JSON Schema
```json
{
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "$id": "https://example.com/product.schema.json",
    "$defs": {
        "hsiBand": {
            "description": "Represents a single HSI band including band parameters (FWHM, etc). Used to link back to equations.",
            "type": "object",
            "properties": {
                "band_index": {
                    "description": "Index of band in geotiff/file. Starts from 1",
                    "type": "integer"
                },
                "cwl_nm": {
                    "description": "Centre wavelength of band in nanometres",
                    "type": "integer"
                },
                "fwhm_nm": {
                    "description": "Full-width-half-max (FWHM) of band (i.e. bandwidth).",
                    "type": "number"
                },
                "approximate_match": {
                    "description": "If true, it only matches the required band in the equation approximately (i.e. over 5nm away from band). Bands more than 10nm away are not mapped.",
                    "type": "boolean"
                }
            }
        }
    },
    "title": "Wyvern Index Library Item",
    "description": "An item in the Wyvern hyperspectral index library",
    "type": "object",
    "properties": {
        "name": {
            "description": "Name of the hyperspectral index",
            "type": "string"
        },
        "description": {
            "description": "Rich text description of the hyperspectral index, including relevant caveats/notes. Add as much colour as possible here!",
            "type": "string"
        },
        "categories": {
            "description": "Array of categories. These should be high level (e.g. vegetation, water, geology, etc).",
            "type": "array",
            "items": {
                "type": "string"
            },
            "minItems": 1,
            "uniqueItems": true
        },
        "keywords": {
            "description": "Array of keywords. These should be focused (e.g. chlorophyll, stress, iron, broadband, normalized difference, etc).",
            "type": "array",
            "items": {
                "type": "string"
            },
            "minItems": 1,
            "uniqueItems": true
        },
        "equation": {
            "description": "Simple text equation for the HSI index",
            "type": "string"
        },
        "latex_equation": {
            "description": "LaTEX/KaTEX compatible equation for rich rendering",
            "type": "string"
        },
        "band_ranges": {
            "description": "Optional. Named wavelength ranges for indices defined on reflectance integrated over a range rather than on single bands. Each name is used as a variable in the equation. The bands inside each range are listed in band_mappings.",
            "type": "object",
            "propertyNames": {
                "pattern": ".*"
            },
            "additionalProperties": {
                "type": "object",
                "properties": {
                    "start_nm": {
                        "description": "Start of the range in nanometres",
                        "type": "number"
                    },
                    "end_nm": {
                        "description": "End of the range in nanometres",
                        "type": "number"
                    },
                    "method": {
                        "description": "How to integrate reflectance over the range. 'trapezoid' is the trapezoidal rule over the band centres inside the range.",
                        "type": "string",
                        "enum": ["trapezoid"]
                    }
                },
                "required": ["start_nm", "end_nm", "method"]
            }
        },
        "parameters": {
            "description": "Optional. Named constants in the equation whose value comes from the paper or has to be chosen, such as SAVI's soil factor L. Each name is used as a variable in the equation, so the value can be changed without rewriting it.",
            "type": "object",
            "propertyNames": {
                "pattern": "^[A-Za-z_][A-Za-z0-9_]*$"
            },
            "additionalProperties": {
                "type": "object",
                "properties": {
                    "symbol": {
                        "description": "LaTeX symbol shown on the card, e.g. \\gamma. Defaults to the parameter name",
                        "type": "string"
                    },
                    "value": {
                        "description": "Value to use by default",
                        "type": "number"
                    },
                    "range": {
                        "description": "Optional. Range of values the paper gives or tests, as [min, max]",
                        "type": "array",
                        "items": {"type": "number"},
                        "minItems": 2,
                        "maxItems": 2
                    },
                    "description": {
                        "description": "What the parameter does and where its value comes from",
                        "type": "string"
                    }
                },
                "required": ["value", "description"]
            }
        },
        "band_mappings": {
            "description": "Band mapping objects for each compatible satellite",
            "type": "object",
            "properties": {
                "Standard VNIR": {
                    "description": "Band mappings for Dragonette-001",
                    "type": "object",
                    "propertyNames": {
                        "pattern": ".*"
                    },
                    "additionalProperties": {
                        "$ref": "#/$defs/hsiBand"
                    }
                },
                "Extended VNIR": {
                    "description": "Band mappings for all other satellites. Every satellite except Dragonette-001 has the same band set.",
                    "type": "object",
                    "propertyNames": {
                        "pattern": ".*"
                    },
                    "additionalProperties": {
                        "$ref": "#/$defs/hsiBand"
                    }
                }
            }
        },
        "compatible_satellites": {
            "description": "Array of compatible satellites.",
            "type": "array",
            "items": {
                "type": "string"
            },
            "minItems": 1,
            "uniqueItems": true
        },
        "approximate_match": {
            "description": "Boolean, True if one or more bands in the index are off by over 5nm (up to 10nm)",
            "type": "boolean"
        },
        "citations": {
            "description": "An array of matching citations/links to resources",
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "paper": {
                        "description": "Name of publication or link",
                        "type": "string"
                    },
                    "authors": {
                        "description": "Authors of the paper and/or publication",
                        "type": ["string", "null"]
                    },
                    "doi": {
                        "description": "DOI (Digital Object Identifier) used to generate URLs back to the paper",
                        "type": ["string", "null"]
                    },
                    "link": {
                        "description": "URL for a link. Will render seperately from the DOI",
                        "type": ["string", "null"]
                    }
                }
            }
        },
        "aliases": {
            "description": "Optional. Other names for this index: the same formula, a rescaled form of it (e.g. a normalized difference of the same ratio), or the same formula on bands a few nanometres apart. Each alias carries its own citations.",
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "name": {
                        "description": "Name of the alias",
                        "type": "string"
                    },
                    "citations": {
                        "description": "Citations for the alias, in the same format as the index citations",
                        "type": "array"
                    }
                },
                "required": ["name", "citations"]
            }
        }
    },
    "required": [
        "name",
        "description",
        "categories",
        "keywords",
        "equation",
        "latex_equation",
        "band_mappings",
        "compatible_satellites",
        "approximate_match",
        "citations"
    ]
}
```