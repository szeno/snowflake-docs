Categories:
:   [String & binary functions](/sql-reference/functions-string) (AI Functions)

# AI\_COMPLETE (Prompt object)

Generates a response (completion) for a prompt object. The prompt combines text with one or more
[FILE objects](/sql-reference/functions/to_file), which can contain images, documents, audio, or video. The input types
you can use depend on the model. For limits by model and input type, see
[Model limitations](/user-guide/snowflake-cortex/ai-multimodal#model-limitations) and
[document limits](/user-guide/snowflake-cortex/ai-complete-document-intelligence#supported-models-and-limitations).

## Syntax

The function can be used with either positional or named argument syntax.

Copy code

```
AI_COMPLETE(
    <model>, <prompt> [ , <model_parameters> ] )
```

## Arguments

`model`
:   A string specifying the model to be used. For text only inputs, you can use one of the following models:

    - `claude-haiku-4-5`
    - `claude-haiku-5-5`
    - `claude-opus-4-5`
    - `claude-opus-4-6`
    - `claude-opus-4-7`
    - `claude-opus-4-8`
    - `claude-opus-5`
    - `claude-opus-5-5`
    - `claude-sonnet-4-5`
    - `claude-sonnet-4-6`
    - `claude-sonnet-5`
    - `claude-sonnet-5-5`
    - `gemini-3.1-flash-lite`
    - `gemini-3.1-pro`
    - `gemini-3.5-flash`
    - `gemini-3.7-flash`
    - `gemini-3.8-flash`
    - `gemini-4-argon`
    - `gemini-4-carbon`
    - `gemini-4-hydrogen`
    - `glm-5.3`
    - `grok-4.7`
    - `kimi-k3.1-pro`
    - `llama3.1-8b`
    - `llama3.3-70b`
    - `mistral-large3`
    - `openai-gpt-5`
    - `openai-gpt-5-mini`
    - `openai-gpt-5-nano`
    - `openai-gpt-5.1`
    - `openai-gpt-5.2`
    - `openai-gpt-5.4`
    - `openai-gpt-5.4-mini`
    - `openai-gpt-5.4-nano`
    - `qwen3-32b`
    - `qwen3-next-80b-a3b`
    - `qwen3-vl-235b-a22b`

    Model availability changes over time. A model in the
    [legacy](/user-guide/snowflake-cortex/aisql-regional-availability#label-cortex-model-lifecycle)
    state can only be used by accounts that used it before its legacy date, and a model past its
    end-of-life date can’t be used by any account. Run
    [SHOW CORTEX BASE MODELS](/sql-reference/sql/show-cortex-base-models) to see which models are
    currently available to your account and their lifecycle status.

    For image inputs, you can use one of the following models:

    - `claude-haiku-4-5`
    - `claude-haiku-5-5`
    - `claude-opus-4-5`
    - `claude-opus-4-6`
    - `claude-opus-4-7`
    - `claude-opus-4-8`
    - `claude-opus-5`
    - `claude-opus-5-5`
    - `claude-sonnet-4-5`
    - `claude-sonnet-4-6`
    - `claude-sonnet-5`
    - `claude-sonnet-5-5`
    - `gemini-3.1-flash-lite`
    - `gemini-3.1-pro`
    - `gemini-3.5-flash`
    - `gemini-3.7-flash`
    - `gemini-3.8-flash`
    - `gemini-4-argon`
    - `gemini-4-carbon`
    - `gemini-4-hydrogen`
    - `kimi-k3.1-pro`
    - `openai-gpt-5`
    - `openai-gpt-5-mini`
    - `openai-gpt-5-nano`
    - `openai-gpt-5.1`
    - `openai-gpt-5.2`
    - `openai-gpt-5.4`

    For document inputs, you can use one of the following models:

    - `claude-haiku-4-5`
    - `claude-haiku-5-5`
    - `claude-opus-4-5`
    - `claude-opus-4-6`
    - `claude-opus-4-7`
    - `claude-opus-4-8`
    - `claude-opus-5`
    - `claude-opus-5-5`
    - `claude-sonnet-4-5`
    - `claude-sonnet-4-6`
    - `claude-sonnet-5`
    - `claude-sonnet-5-5`
    - `gemini-3.1-flash-lite`
    - `gemini-3.1-pro`
    - `gemini-3.5-flash`
    - `gemini-3.7-flash`
    - `gemini-3.8-flash`
    - `gemini-4-argon`
    - `gemini-4-carbon`
    - `gemini-4-hydrogen`

    For audio inputs, you can use one of the following models:

    - `gemini-3.1-flash-lite`
    - `gemini-3.1-pro`
    - `gemini-3.5-flash`
    - `gemini-3.7-flash`
    - `gemini-3.8-flash`
    - `gemini-4-argon`
    - `gemini-4-carbon`
    - `gemini-4-hydrogen`

    For video inputs, you can use one of the following models:

    - `gemini-3.1-flash-lite`
    - `gemini-3.1-pro`
    - `gemini-3.5-flash`
    - `gemini-3.7-flash`
    - `gemini-3.8-flash`
    - `gemini-4-argon`
    - `gemini-4-carbon`
    - `gemini-4-hydrogen`

    Supported models might have different [costs](/user-guide/snowflake-cortex/aisql-cost#label-cortex-llm-cost-considerations).

    Bring-your-own model: Open preview

    Alternatively, specify the name of a Snowpark Container Services model inference service that hosts your own text generation or vision-language model. Image inputs require a vision-language model. For supported file types, availability, prerequisites, and access requirements, see [Bring-your-own model for AI\_COMPLETE](/developer-guide/snowflake-ml/inference/spcs-ai-complete).

`prompt`
:   A [prompt](/sql-reference/functions/prompt) object containing text and, optionally, one or more files. Depending on the
    model, the files can be images, documents, audio, or video. You can combine input types in a single prompt if the model
    supports each of them.

`model_parameters`
:   An [object](/sql-reference/data-types-semistructured#label-data-type-object) containing zero or more of the following options that affect the model’s
    hyperparameters. See [LLM Settings](https://www.promptingguide.ai/introduction/settings).

    - `temperature`: A value from 0 to 1 (inclusive) that controls the randomness of the output of the language model. A
      higher temperature (for example, 0.7) results in more diverse and random output, while a lower temperature (such as
      0.2) makes the output more deterministic and focused.

      Default: 0
    - `top_p`: A value from 0 to 1 (inclusive) that controls the randomness and diversity of the language model,
      generally used as an alternative to `temperature`. The difference is that `top_p` restricts the set of possible tokens
      that the model outputs, while `temperature` influences which tokens are chosen at each step.

      Default: 0
    - `max_tokens`: Sets the maximum number of output tokens in the response. Small values can result in truncated responses.

      Default: 4096
    - `guardrails`: Filters potentially unsafe and harmful responses from a language model using [Cortex Guard](/sql-reference/functions/ai_complete-single-string#label-cortex-llm-complete-cortex-guard).
      Either `TRUE` or `FALSE`. The default value is `FALSE`.

Important

If you’re using `AI_COMPLETE` with a prompt object and a Snowflake-hosted Cortex model, you can’t provide a JSON schema to get a structured output as a response. For the arguments supported by models deployed on Snowpark Container Services, see [Syntax](/developer-guide/snowflake-ml/inference/spcs-ai-complete#syntax).

To get a structured output as the response, use the *response\_format* parameter with [AI\_COMPLETE (Single string)](/sql-reference/functions/ai_complete-single-string). For more information using structured outputs, see [AI\_COMPLETE (Structured outputs)](/sql-reference/functions/ai_complete-structured-outputs).

## Example

### Passing multiple images as the input

The following example compares two images by passing both as input to the AI\_COMPLETE function and asking whether both are pictures of cats:

Copy code

```
SELECT AI_COMPLETE('claude-sonnet-5',
  PROMPT('Are both image {0} and image {1} pictures of cats?',
    TO_FILE('@myimages', 'sleepingcat.png'), TO_FILE('@myimages', 'jumpingcat.png'))) AS image_classification;
```

### Batch processing images from a directory or table

For batch processing of multiple images, performing the same operation on each, store the image files in the same stage.
Apply the AI\_COMPLETE function to each row of the table.

Note

The stage must have a [directory table](/user-guide/data-load-dirtables) to retrieve the paths to its files.

First, create the table by retrieving the image locations from the directory, convert these to FILE objects, and
storing the resulting FILE objects in a column in a table. Use SQL like the following:

Copy code

```
CREATE TABLE image_table AS
    (SELECT TO_FILE('@myimages', RELATIVE_PATH) AS img_file FROM DIRECTORY(@myimages));
```

Then, apply the AI\_COMPLETE function to the column containing the FILE objects. The following example classifies each image in the table:

Copy code

```
SELECT AI_COMPLETE('claude-sonnet-4-6',
    PROMPT('Classify the input image {0} in no more than 2 words. Respond in JSON', img_file)) AS image_classification
FROM image_table;
```

Response:

```
{ "classification": "Inflation Rates" }
{ "classification": "beverage refrigerator" }
{ "classification": "Space Needle" }
{ "classification": "Modern Kitchen" }
{ "classification": "Pie Chart" }
{ "classification": "Economic Graph" }
{ "classification": "Persian Cat" }
{ "classification": "Labrador Retriever" }
{ "classification": "Jedi Cat" }
{ "classification": "Sleeping cat" }
{ "classification": "Persian Cat" }
{ "classification": "Garden Costume" }
{ "classification": "Floral Fashion" }
```

If you already have a table with paths to the images, you can use the [TO\_FILE function](/sql-reference/functions/to_file) to construct the FILE
objects within the query:

Copy code

```
SELECT AI_COMPLETE('openai-gpt-5.4',
    PROMPT('Classify the input image {0} in no more than 2 words. Respond in JSON',
        TO_FILE('@myimages', img_path))) AS image_classification
FROM image_table;
```

You can also retrieve the images to be processed directly from a stage’s directory, as shown here:

Copy code

```
SELECT AI_COMPLETE('gemini-3.1-pro',
    PROMPT('Classify the input image {0} in no more than 2 words. Respond in JSON',
        TO_FILE('@myimages', RELATIVE_PATH))) as image_classification
FROM DIRECTORY(@myimages);
```

### Providing images and prompts in a table

To perform a different operation on each image in a table, provide the images and their corresponding prompts in a
table. In the following example, the table contains the stage path of each image in the `img_path` column and the
prompt in the `prompt` column.

Copy code

```
SELECT AI_COMPLETE('openai-gpt-5-mini',
    PROMPT('Given the input image {0}, {1}. Respond in JSON',
        TO_FILE('@myimages', img_path), prompt)) AS image_result
FROM image_table;
```

## Usage notes for processing images

The following notes apply to Snowflake-hosted Cortex models. For models deployed on Snowpark Container Services, see [Usage notes for processing images](/developer-guide/snowflake-ml/inference/spcs-ai-complete#supported-file-types).

- To process multiple images, specify a prompt object in the function call that defines a prompt template and the associated image files. You can use the [PROMPT](/sql-reference/functions/prompt) function to create this object. The prompt template can contain numbered placeholders (*{0}*, *{1}*, etc.) that correspond to the images in the prompt object. Use the [TO\_FILE](/sql-reference/functions/to_file) function to specify the document files in the prompt object.
- Image support depends on the model. See the image model list under [Arguments](#arguments). Gemini models listed
  for audio or video inputs also accept audio or video files in the same prompt; see
  [Usage notes for processing audio and video](#usage-notes-for-processing-audio-and-video). Other models accept only
  text and images.
- Supported image formats:

  - `.jpg`
  - `.jpeg`
  - `.png`
  - `.gif`
  - `.webp`

  The `pixtral` and `llama4` models also support `.bmp`.
- The maximum image size is 10 MB for most models, and 3.75 MB for `claude` models. `claude` models do not support images with resolutions above 8000x8000.
- The stage containing the images must have server-side encryption enabled. Client-side encrypted stages are not supported.
- The function does not support custom network policies.
- Stage names are case-insensitive; paths are case-sensitive.

## Usage notes for processing documents

The following notes apply to Snowflake-hosted Cortex models. For models deployed on Snowpark Container Services, see [Usage notes for processing documents](/developer-guide/snowflake-ml/inference/spcs-ai-complete#pdf-files).

- To process multiple documents, specify a prompt object in the function call that defines a prompt template and the associated document files. You can use the [PROMPT](/sql-reference/functions/prompt) function to create this object. The prompt template can contain numbered placeholders (*{0}*, *{1}*, etc.) that correspond to the documents in the prompt object. Use the [TO\_FILE](/sql-reference/functions/to_file) function to specify the document files in the prompt object.
- Document support depends on the model. See the document model list under [Arguments](#arguments). Gemini models
  listed for audio or video inputs also accept audio or video files in the same prompt; see
  [Usage notes for processing audio and video](#usage-notes-for-processing-audio-and-video). Claude models accept only
  text, images, and documents.
- All models support these formats: `.txt`, `.md`, and `.pdf`. Claude models also support `.txt`, `.md`, `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.csv`, and `.xhtml`.
- Claude models have a maximum document size of 22 MB. Gemini models have a maximum document size of 37.5 MB.
- Claude models accept up to 5 documents per prompt. Gemini models accept up to 20 documents per prompt. For context
  windows and page limits, see
  [Supported models and limitations](/user-guide/snowflake-cortex/ai-complete-document-intelligence#supported-models-and-limitations)
  in [AI\_COMPLETE with documents](/user-guide/snowflake-cortex/ai-complete-document-intelligence).
- The function does not support custom network policies.
- Stage names are case-insensitive; paths are case-sensitive.

## Usage notes for processing audio and video

The following notes apply to Snowflake-hosted Cortex models.

- Only the Gemini models listed for audio inputs under [Arguments](#arguments) accept audio files. Only the Gemini models listed for video inputs accept video files.
- Supported audio formats: `.wav`, `.mp3`, `.aiff`, `.aac`, `.ogg`, `.flac`, `.m4a`, `.mp4`, `.pcm`, and `.webm`.
- Supported video formats: `.mp4`, `.mpeg`, `.mov`, `.avi`, `.flv`, `.mpg`, `.webm`, `.wmv`, and `.3gpp`.
- A single prompt can include up to 20 image files, 10 audio files, and 10 video files, with a combined size of up to
  100 MB. For context windows and other limits, see
  [Model limitations](/user-guide/snowflake-cortex/ai-multimodal#model-limitations).
- The stage containing the files must have server-side encryption enabled. Client-side encrypted stages are not supported.
- The function does not support custom network policies.
- Stage names are case-insensitive; paths are case-sensitive.

Note

AI\_COMPLETE is the updated version of [COMPLETE](/sql-reference/functions/complete-snowflake-cortex).
For the latest functionality, use AI\_COMPLETE.

## Legal notices

Refer to [Snowflake AI and ML](/guides-overview-ai-features) for legal notices.
