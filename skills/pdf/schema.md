``` JSON
{
  $schema: https://json-schema.org/draft/2020-12/schema,
  title: PDF Parsed Data to DOCX Intermediate Model,
  description: Two-layer schema for DOCX generation: core fields are required, fidelity fields are optional.,
  type: object,
  additionalProperties: false,
  required: [version, meta, page, styles, blocks
  ],
  properties: {
    version: { type: string, pattern: ^1\\.0(\\.\\d+)?$
    },
    profile: { type: string, enum: [core, fidelity
      ], default: core
    },
    meta: { $ref: #/$defs/meta
    },
    page: { $ref: #/$defs/page
    },
    styles: { $ref: #/$defs/styles
    },
    blocks: {
      type: array,
      minItems: 1,
      items: { $ref: #/$defs/block
      }
    },
    footnotes: {
      type: array,
      items: { $ref: #/$defs/footnote
      }
    },
    comments: {
      type: array,
      items: { $ref: #/$defs/comment
      }
    }
  },
  $comment: Semantic checks outside JSON Schema: table.widthDxa == sum(columnWidthsDxa); each row's cells align with columns/colSpan; list continuity by listId; unique ids for footnotes/comments; preserveSpace=true when run.text has leading/trailing spaces.,
  $defs: {
    idString: {
      type: string,
      minLength: 1,
      maxLength: 128,
      pattern: ^[A-Za-z0-9._:-
      ]+$
    },
    colorHex: {
      type: string,
      pattern: ^[
        0-9A-Fa-f
      ]{
        6
      }$
    },
    dxa: {
      type: integer,
      minimum: 0
    },
    dxaPositive: {
      type: integer,
      minimum: 1
    },
    halfPt: {
      type: integer,
      minimum: 2
    },
    meta: {
      type: object,
      additionalProperties: false,
      properties: {
        title: { type: string
        },
        author: { type: string
        },
        subject: { type: string
        },
        keywords: {
          type: array,
          items: { type: string
          },
          uniqueItems: true
        },
        language: {
          type: string,
          pattern: ^[A-Za-z
          ]{
            2,
            3
          }(?:-[A-Za-z0-9
          ]{
            2,
            8
          })*$
        },
        sourceFile: { type: string
        },
        createdAt: { type: string, format: date-time
        },
        updatedAt: { type: string, format: date-time
        }
      }
    },
    marginsDxa: {
      type: object,
      additionalProperties: false,
      required: [top, right, bottom, left
      ],
      properties: {
        top: { $ref: #/$defs/dxa
        },
        right: { $ref: #/$defs/dxa
        },
        bottom: { $ref: #/$defs/dxa
        },
        left: { $ref: #/$defs/dxa
        }
      }
    },
    page: {
      type: object,
      additionalProperties: false,
      required: [widthDxa, heightDxa, marginsDxa
      ],
      properties: {
        widthDxa: { $ref: #/$defs/dxaPositive
        },
        heightDxa: { $ref: #/$defs/dxaPositive
        },
        orientation: { type: string, enum: [portrait, landscape
          ]
        },
        marginsDxa: { $ref: #/$defs/marginsDxa
        }
      }
    },
    runDefaults: {
      type: object,
      additionalProperties: false,
      properties: {
        font: { type: string, minLength: 1
        },
        sizeHalfPt: { $ref: #/$defs/halfPt
        },
        bold: { type: boolean
        },
        italics: { type: boolean
        },
        underline: { type: string, enum: [none, single, double, dotted, dash
          ]
        },
        color: { $ref: #/$defs/colorHex
        }
      }
    },
    styles: {
      type: object,
      additionalProperties: false,
      required: [defaultFont, defaultSizeHalfPt
      ],
      properties: {
        defaultFont: { type: string, minLength: 1
        },
        defaultSizeHalfPt: { $ref: #/$defs/halfPt
        },
        paragraphStyles: {
          type: array,
          items: { $ref: #/$defs/paragraphStyleDef
          }
        },
        characterStyles: {
          type: array,
          items: { $ref: #/$defs/characterStyleDef
          }
        }
      }
    },
    paragraphStyleDef: {
      type: object,
      additionalProperties: false,
      required: [id, name
      ],
      properties: {
        id: { $ref: #/$defs/idString
        },
        name: { type: string, minLength: 1
        },
        basedOn: { $ref: #/$defs/idString
        },
        next: { $ref: #/$defs/idString
        },
        quickFormat: { type: boolean
        },
        outlineLevel: { type: integer, minimum: 0, maximum: 8
        },
        run: { $ref: #/$defs/runDefaults
        },
        paragraph: { $ref: #/$defs/paragraphFormat
        }
      }
    },
    characterStyleDef: {
      type: object,
      additionalProperties: false,
      required: [id, name
      ],
      properties: {
        id: { $ref: #/$defs/idString
        },
        name: { type: string, minLength: 1
        },
        basedOn: { $ref: #/$defs/idString
        },
        run: { $ref: #/$defs/runDefaults
        }
      }
    },
    bbox: {
      type: object,
      additionalProperties: false,
      required: [xPt, yPt, widthPt, heightPt
      ],
      properties: {
        xPt: { type: number, minimum: 0
        },
        yPt: { type: number, minimum: 0
        },
        widthPt: { type: number, minimum: 0
        },
        heightPt: { type: number, minimum: 0
        }
      }
    },
    tabStop: {
      type: object,
      additionalProperties: false,
      required: [type, positionDxa
      ],
      properties: {
        type: { type: string, enum: [left, right, center, decimal, bar
          ]
        },
        positionDxa: { $ref: #/$defs/dxaPositive
        },
        leader: { type: string, enum: [none, dot, hyphen, underscore
          ]
        }
      }
    },
    spacing: {
      type: object,
      additionalProperties: false,
      properties: {
        beforeDxa: { $ref: #/$defs/dxa
        },
        afterDxa: { $ref: #/$defs/dxa
        },
        lineDxa: { $ref: #/$defs/dxaPositive
        },
        lineRule: { type: string, enum: [auto, exact, atLeast
          ]
        }
      }
    },
    indent: {
      type: object,
      additionalProperties: false,
      properties: {
        leftDxa: { $ref: #/$defs/dxa
        },
        rightDxa: { $ref: #/$defs/dxa
        },
        firstLineDxa: { $ref: #/$defs/dxa
        },
        hangingDxa: { $ref: #/$defs/dxa
        }
      },
      not: { required: [firstLineDxa, hangingDxa
        ]
      }
    },
    border: {
      type: object,
      additionalProperties: false,
      required: [style, size, color
      ],
      properties: {
        style: { type: string, enum: [none, single, double, dashed, dotted
          ]
        },
        size: { type: integer, minimum: 0, maximum: 96
        },
        color: { $ref: #/$defs/colorHex
        }
      }
    },
    paragraphBorders: {
      type: object,
      additionalProperties: false,
      properties: {
        top: { $ref: #/$defs/border
        },
        bottom: { $ref: #/$defs/border
        },
        left: { $ref: #/$defs/border
        },
        right: { $ref: #/$defs/border
        }
      }
    },
    paragraphFormat: {
      type: object,
      additionalProperties: false,
      properties: {
        styleId: { $ref: #/$defs/idString
        },
        align: { type: string, enum: [left, center, right, justify
          ]
        },
        spacing: { $ref: #/$defs/spacing
        },
        indent: { $ref: #/$defs/indent
        },
        keepNext: { type: boolean
        },
        keepLines: { type: boolean
        },
        widowControl: { type: boolean
        },
        pageBreakBefore: { type: boolean
        },
        tabStops: {
          type: array,
          items: { $ref: #/$defs/tabStop
          }
        },
        borders: { $ref: #/$defs/paragraphBorders
        }
      }
    },
    link: {
      oneOf: [
        {
          type: object,
          additionalProperties: false,
          required: [type, url
          ],
          properties: {
            type: { const: external
            },
            url: { type: string, format: uri
            }
          }
        },
        {
          type: object,
          additionalProperties: false,
          required: [type, anchor
          ],
          properties: {
            type: { const: internal
            },
            anchor: { $ref: #/$defs/idString
            }
          }
        }
      ]
    },
    change: {
      type: object,
      additionalProperties: false,
      required: [kind, id, author, date
      ],
      properties: {
        kind: { type: string, enum: [ins, del
          ]
        },
        id: { type: integer, minimum: 1
        },
        author: { type: string, minLength: 1
        },
        date: { type: string, format: date-time
        }
      }
    },
    run: {
      type: object,
      additionalProperties: false,
      required: [text
      ],
      properties: {
        text: { type: string
        },
        font: { type: string, minLength: 1
        },
        sizeHalfPt: { $ref: #/$defs/halfPt
        },
        bold: { type: boolean
        },
        italics: { type: boolean
        },
        underline: { type: string, enum: [none, single, double, dotted, dash
          ]
        },
        strike: { type: boolean
        },
        smallCaps: { type: boolean
        },
        allCaps: { type: boolean
        },
        color: { $ref: #/$defs/colorHex
        },
        highlight: {
          type: string,
          enum: [
            none,
            yellow,
            green,
            cyan,
            magenta,
            blue,
            red,
            darkBlue,
            darkCyan,
            darkGreen,
            darkMagenta,
            darkRed,
            darkYellow,
            lightGray,
            darkGray,
            black
          ]
        },
        script: { type: string, enum: [normal, subscript, superscript
          ]
        },
        link: { $ref: #/$defs/link
        },
        footnoteRef: { type: integer, minimum: 1
        },
        bookmarkStart: { $ref: #/$defs/idString
        },
        bookmarkEnd: { $ref: #/$defs/idString
        },
        change: { $ref: #/$defs/change
        },
        commentIds: {
          type: array,
          items: { type: integer, minimum: 0
          },
          uniqueItems: true
        },
        preserveSpace: { type: boolean
        }
      }
    },
    blockBase: {
      type: object,
      properties: {
        id: { $ref: #/$defs/idString
        },
        pageIndex: { type: integer, minimum: 0
        },
        bbox: { $ref: #/$defs/bbox
        },
        readingOrder: { type: integer, minimum: 0
        },
        confidence: { type: number, minimum: 0, maximum: 1
        },
        change: { $ref: #/$defs/change
        },
        commentIds: {
          type: array,
          items: { type: integer, minimum: 0
          },
          uniqueItems: true
        }
      }
    },
    headingBlock: {
      allOf: [
        { $ref: #/$defs/blockBase
        },
        {
          type: object,
          required: [type, level, runs
          ],
          properties: {
            type: { const: heading
            },
            level: { type: integer, minimum: 1, maximum: 6
            },
            paragraph: { $ref: #/$defs/paragraphFormat
            },
            runs: {
              type: array,
              minItems: 1,
              items: { $ref: #/$defs/run
              }
            }
          }
        }
      ],
      unevaluatedProperties: false
    },
    paragraphBlock: {
      allOf: [
        { $ref: #/$defs/blockBase
        },
        {
          type: object,
          required: [type, runs
          ],
          properties: {
            type: { const: paragraph
            },
            paragraph: { $ref: #/$defs/paragraphFormat
            },
            runs: {
              type: array,
              minItems: 1,
              items: { $ref: #/$defs/run
              }
            }
          }
        }
      ],
      unevaluatedProperties: false
    },
    listItemBlock: {
      allOf: [
        { $ref: #/$defs/blockBase
        },
        {
          type: object,
          required: [type, ordered, level, listId, runs
          ],
          properties: {
            type: { const: listItem
            },
            ordered: { type: boolean
            },
            level: { type: integer, minimum: 0, maximum: 8
            },
            listId: { $ref: #/$defs/idString
            },
            numberFormat: {
              type: string,
              enum: [decimal, upperRoman, lowerRoman, upperLetter, lowerLetter, bullet
              ]
            },
            startAt: { type: integer, minimum: 1
            },
            restart: { type: boolean
            },
            paragraph: { $ref: #/$defs/paragraphFormat
            },
            runs: {
              type: array,
              minItems: 1,
              items: { $ref: #/$defs/run
              }
            }
          }
        }
      ],
      unevaluatedProperties: false
    },
    shading: {
      type: object,
      additionalProperties: false,
      required: [fill, type
      ],
      properties: {
        fill: { $ref: #/$defs/colorHex
        },
        type: { type: string, enum: [clear, solid
          ]
        }
      }
    },
    tableBorders: {
      type: object,
      additionalProperties: false,
      properties: {
        top: { $ref: #/$defs/border
        },
        bottom: { $ref: #/$defs/border
        },
        left: { $ref: #/$defs/border
        },
        right: { $ref: #/$defs/border
        },
        insideH: { $ref: #/$defs/border
        },
        insideV: { $ref: #/$defs/border
        }
      }
    },
    tableCell: {
      type: object,
      additionalProperties: false,
      required: [widthDxa, blocks
      ],
      properties: {
        widthDxa: { $ref: #/$defs/dxaPositive
        },
        colSpan: { type: integer, minimum: 1
        },
        rowSpan: { type: integer, minimum: 1
        },
        verticalAlign: { type: string, enum: [top, center, bottom
          ]
        },
        marginsDxa: { $ref: #/$defs/marginsDxa
        },
        shading: { $ref: #/$defs/shading
        },
        borders: { $ref: #/$defs/tableBorders
        },
        blocks: {
          type: array,
          minItems: 1,
          items: { $ref: #/$defs/blockInCell
          }
        }
      }
    },
    tableRow: {
      type: object,
      additionalProperties: false,
      required: [cells
      ],
      properties: {
        isHeader: { type: boolean
        },
        heightDxa: { $ref: #/$defs/dxaPositive
        },
        cells: {
          type: array,
          minItems: 1,
          items: { $ref: #/$defs/tableCell
          }
        }
      }
    },
    tableBlock: {
      allOf: [
        { $ref: #/$defs/blockBase
        },
        {
          type: object,
          required: [type, widthDxa, columnWidthsDxa, rows
          ],
          properties: {
            type: { const: table
            },
            widthDxa: { $ref: #/$defs/dxaPositive
            },
            columnWidthsDxa: {
              type: array,
              minItems: 1,
              items: { $ref: #/$defs/dxaPositive
              }
            },
            rows: {
              type: array,
              minItems: 1,
              items: { $ref: #/$defs/tableRow
              }
            },
            layout: { type: string, enum: [fixed, autofit
              ]
            },
            alignment: { type: string, enum: [left, center, right
              ]
            },
            indentDxa: { $ref: #/$defs/dxa
            },
            borders: { $ref: #/$defs/tableBorders
            },
            cellMarginsDxa: { $ref: #/$defs/marginsDxa
            },
            headerRowCount: { type: integer, minimum: 0
            }
          }
        }
      ],
      unevaluatedProperties: false
    },
    imageAlt: {
      type: object,
      additionalProperties: false,
      required: [title, description, name
      ],
      properties: {
        title: { type: string
        },
        description: { type: string
        },
        name: { type: string
        }
      }
    },
    imageBlock: {
      allOf: [
        { $ref: #/$defs/blockBase
        },
        {
          type: object,
          required: [type, mime, dataBase64, widthPx, heightPx, alt
          ],
          properties: {
            type: { const: image
            },
            mime: {
              type: string,
              enum: [image/png, image/jpeg, image/gif, image/bmp, image/svg+xml
              ]
            },
            dataBase64: {
              type: string,
              minLength: 1,
              pattern: ^[A-Za-z0-9+/=\\r\\n
              ]+$,
              contentEncoding: base64
            },
            widthPx: { type: integer, minimum: 1
            },
            heightPx: { type: integer, minimum: 1
            },
            alt: { $ref: #/$defs/imageAlt
            },
            captionRuns: {
              type: array,
              items: { $ref: #/$defs/run
              }
            }
          }
        }
      ],
      unevaluatedProperties: false
    },
    pageBreakBlock: {
      allOf: [
        { $ref: #/$defs/blockBase
        },
        {
          type: object,
          required: [type
          ],
          properties: {
            type: { const: pageBreak
            }
          }
        }
      ],
      unevaluatedProperties: false
    },
    sectionColumns: {
      type: object,
      additionalProperties: false,
      required: [count, equalWidth
      ],
      properties: {
        count: { type: integer, minimum: 1, maximum: 4
        },
        spaceDxa: { $ref: #/$defs/dxa
        },
        equalWidth: { type: boolean
        },
        widthsDxa: {
          type: array,
          minItems: 1,
          items: { $ref: #/$defs/dxaPositive
          }
        },
        separateLine: { type: boolean
        }
      },
      allOf: [
        {
          if: {
            properties: { equalWidth: { const: false
              }
            },
            required: [equalWidth
            ]
          },
          then: { required: [widthsDxa
            ]
          }
        }
      ]
    },
    sectionBreakBlock: {
      allOf: [
        { $ref: #/$defs/blockBase
        },
        {
          type: object,
          required: [type, sectionType
          ],
          properties: {
            type: { const: sectionBreak
            },
            sectionType: {
              type: string,
              enum: [nextPage, continuous, nextColumn, evenPage, oddPage
              ]
            },
            page: { $ref: #/$defs/page
            },
            columns: { $ref: #/$defs/sectionColumns
            }
          }
        }
      ],
      unevaluatedProperties: false
    },
    block: {
      oneOf: [
        { $ref: #/$defs/headingBlock
        },
        { $ref: #/$defs/paragraphBlock
        },
        { $ref: #/$defs/listItemBlock
        },
        { $ref: #/$defs/tableBlock
        },
        { $ref: #/$defs/imageBlock
        },
        { $ref: #/$defs/pageBreakBlock
        },
        { $ref: #/$defs/sectionBreakBlock
        }
      ]
    },
    blockInCell: {
      oneOf: [
        { $ref: #/$defs/headingBlock
        },
        { $ref: #/$defs/paragraphBlock
        },
        { $ref: #/$defs/listItemBlock
        },
        { $ref: #/$defs/tableBlock
        },
        { $ref: #/$defs/imageBlock
        }
      ]
    },
    blockInNote: {
      oneOf: [
        { $ref: #/$defs/paragraphBlock
        },
        { $ref: #/$defs/listItemBlock
        },
        { $ref: #/$defs/tableBlock
        }
      ]
    },
    footnote: {
      type: object,
      additionalProperties: false,
      required: [id, blocks
      ],
      properties: {
        id: { type: integer, minimum: 1
        },
        blocks: {
          type: array,
          minItems: 1,
          items: { $ref: #/$defs/blockInNote
          }
        }
      }
    },
    commentAnchor: {
      type: object,
      additionalProperties: false,
      required: [blockId
      ],
      properties: {
        blockId: { $ref: #/$defs/idString
        },
        runStart: { type: integer, minimum: 0
        },
        runEnd: { type: integer, minimum: 0
        }
      },
      dependentRequired: {
        runEnd: [runStart
        ]
      }
    },
    comment: {
      type: object,
      additionalProperties: false,
      required: [id, author, date, text, anchors
      ],
      properties: {
        id: { type: integer, minimum: 0
        },
        author: { type: string, minLength: 1
        },
        date: { type: string, format: date-time
        },
        text: { type: string
        },
        parentId: { type: integer, minimum: 0
        },
        anchors: {
          type: array,
          minItems: 1,
          items: { $ref: #/$defs/commentAnchor
          }
        }
      }
    }
  }
}
```