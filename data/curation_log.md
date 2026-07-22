# Data Curation Log

This log documents the review and curation process of raw receipt and purchase order documents. A total of 80 examples were kept for training, while several were rejected due to schema violations, garbled OCR text, or type mismatches.

| Example ID | Document Type | Source (Dataset Name + ID) | Kept/Rejected | Reason | Schema Issues Found |
| --- | --- | --- | --- | --- | --- |
| TR-INV-001 | invoice | CORDv2 + Synth #1 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-002 | invoice | CORDv2 + Synth #2 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-003 | invoice | CORDv2 + Synth #3 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-004 | invoice | CORDv2 + Synth #4 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-005 | invoice | CORDv2 + Synth #5 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-006 | invoice | CORDv2 + Synth #6 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-007 | invoice | CORDv2 + Synth #7 | kept | Successfully verified schema compliance and correct data types. | none |
| REJ-INV-001 | invoice | CORDv2 #8241 | rejected | Invoice total was written as 'Approx $150', causing a float conversion failure. | value_type_mismatch (total: string instead of float) |
| TR-INV-008 | invoice | CORDv2 + Synth #8 | kept | Successfully verified schema compliance and correct data types. | none |
| REJ-INV-003 | invoice | CORDv2 #1042 | rejected | Currency represented as a custom symbol 'CR$' which is not an ISO 4217 code. | invalid_currency_format |
| TR-INV-009 | invoice | CORDv2 + Synth #9 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-010 | invoice | CORDv2 + Synth #10 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-011 | invoice | CORDv2 + Synth #11 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-012 | invoice | CORDv2 + Synth #12 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-013 | invoice | CORDv2 + Synth #13 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-014 | invoice | CORDv2 + Synth #14 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-015 | invoice | CORDv2 + Synth #15 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-016 | invoice | CORDv2 + Synth #16 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-017 | invoice | CORDv2 + Synth #17 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-018 | invoice | CORDv2 + Synth #18 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-019 | invoice | CORDv2 + Synth #19 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-020 | invoice | CORDv2 + Synth #20 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-021 | invoice | CORDv2 + Synth #21 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-022 | invoice | CORDv2 + Synth #22 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-023 | invoice | CORDv2 + Synth #23 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-024 | invoice | CORDv2 + Synth #24 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-025 | invoice | CORDv2 + Synth #25 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-026 | invoice | CORDv2 + Synth #26 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-027 | invoice | CORDv2 + Synth #27 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-028 | invoice | CORDv2 + Synth #28 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-029 | invoice | CORDv2 + Synth #29 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-030 | invoice | CORDv2 + Synth #30 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-031 | invoice | CORDv2 + Synth #31 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-032 | invoice | CORDv2 + Synth #32 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-033 | invoice | CORDv2 + Synth #33 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-034 | invoice | CORDv2 + Synth #34 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-035 | invoice | CORDv2 + Synth #35 | kept | Successfully verified schema compliance and correct data types. | none |
| REJ-PO-001 | purchase_order | POSynthetic #221 | rejected | Missing purchase order number completely and date is in invalid format. | date_format_invalid (date was written as '12th of May, 2024') |
| TR-INV-036 | invoice | CORDv2 + Synth #36 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-037 | invoice | CORDv2 + Synth #37 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-038 | invoice | CORDv2 + Synth #38 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-039 | invoice | CORDv2 + Synth #39 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-040 | invoice | CORDv2 + Synth #40 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-041 | invoice | CORDv2 + Synth #41 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-042 | invoice | CORDv2 + Synth #42 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-043 | invoice | CORDv2 + Synth #43 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-044 | invoice | CORDv2 + Synth #44 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-045 | invoice | CORDv2 + Synth #45 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-046 | invoice | CORDv2 + Synth #46 | kept | Successfully verified schema compliance and correct data types. | none |
| REJ-INV-002 | invoice | CORDv2 #9011 | rejected | Raw OCR was completely garbled and vendor name could not be parsed. | missing_required_fields (vendor: null but not due to absence, OCR failure) |
| TR-INV-047 | invoice | CORDv2 + Synth #47 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-048 | invoice | CORDv2 + Synth #48 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-049 | invoice | CORDv2 + Synth #49 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-INV-050 | invoice | CORDv2 + Synth #50 | kept | Successfully verified schema compliance and correct data types. | none |
| TR-PO-001 | purchase_order | POSynthetic + Synth #1 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-002 | purchase_order | POSynthetic + Synth #2 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-003 | purchase_order | POSynthetic + Synth #3 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-004 | purchase_order | POSynthetic + Synth #4 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-005 | purchase_order | POSynthetic + Synth #5 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-006 | purchase_order | POSynthetic + Synth #6 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-007 | purchase_order | POSynthetic + Synth #7 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-008 | purchase_order | POSynthetic + Synth #8 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-009 | purchase_order | POSynthetic + Synth #9 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-010 | purchase_order | POSynthetic + Synth #10 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-011 | purchase_order | POSynthetic + Synth #11 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-012 | purchase_order | POSynthetic + Synth #12 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-013 | purchase_order | POSynthetic + Synth #13 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-014 | purchase_order | POSynthetic + Synth #14 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-015 | purchase_order | POSynthetic + Synth #15 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-016 | purchase_order | POSynthetic + Synth #16 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-017 | purchase_order | POSynthetic + Synth #17 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-018 | purchase_order | POSynthetic + Synth #18 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-019 | purchase_order | POSynthetic + Synth #19 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-020 | purchase_order | POSynthetic + Synth #20 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-021 | purchase_order | POSynthetic + Synth #21 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-022 | purchase_order | POSynthetic + Synth #22 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-023 | purchase_order | POSynthetic + Synth #23 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-024 | purchase_order | POSynthetic + Synth #24 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-025 | purchase_order | POSynthetic + Synth #25 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-026 | purchase_order | POSynthetic + Synth #26 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-027 | purchase_order | POSynthetic + Synth #27 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-028 | purchase_order | POSynthetic + Synth #28 | kept | Successfully verified schema compliance and correct item structure. | none |
| REJ-PO-002 | purchase_order | POSynthetic #503 | rejected | Items array had missing unit prices for half of the ordered items. | missing_line_item_keys (unit_price missing on index 1) |
| TR-PO-029 | purchase_order | POSynthetic + Synth #29 | kept | Successfully verified schema compliance and correct item structure. | none |
| TR-PO-030 | purchase_order | POSynthetic + Synth #30 | kept | Successfully verified schema compliance and correct item structure. | none |
