# Community fixture library

The [Captivate Community Fixture Library](https://github.com/NicholasTracy/captivate-fixture-library) is a shared collection of **Captivate-native** fixture definitions—channel maps, emitter layouts, mover calibration, and 3D preview settings. You can browse by **manufacturer** and **model** inside Captivate, the same way you use the QLC+ or Open Fixture Library sources.

You do **not** need git or GitHub experience to contribute a fixture you built.

## Download a fixture

1. In Captivate, open **Fixtures** on the **Universe** page.
2. Click **Add** (+), then **Search For Fixture Online**.
3. Set **Source** to **Captivate Community Library**.
4. Pick a **manufacturer**, then a **model**, and click **Import**.

The fixture is added to your project. You can also import from **QLC+ Fixture Library** or **Open Fixture Library** using the same dialog.

## Share a fixture you built

1. Create or edit your fixture in Captivate (channels, ranges, emitters, groups, 3D model as needed).
2. Set **Manufacturer** and **Fixture Name** on the fixture.
3. Click **Share to Library…**, add optional notes for reviewers, then **Submit to Library**.

### What happens next

1. Captivate asks you to **sign in to GitHub** (a short code is copied to your clipboard; enter it on GitHub if prompted).
2. After you authorize, Captivate submits your definition automatically.
3. You get a link to a GitHub **submission**. A bot prepares the entry for the library; maintainers review and publish it.
4. Once published, everyone can find it under **Captivate Community Library** in **Search For Fixture Online**.

You never create a pull request yourself.

### If sign-in does not work

Captivate may open a submission page in your browser and copy the fixture JSON to your clipboard instead:

1. Paste the JSON into the **Fixture JSON** field.
2. Fill in **Manufacturer** and **Model name** to match your fixture.
3. Submit the form.

The same review process applies.

### Submit from the web (without Captivate)

Use the [fixture submission form](https://github.com/NicholasTracy/captivate-fixture-library/issues/new?template=fixture-submission.yml) on the library repository. Export your fixture from Captivate with **Share to Library…** → **Export JSON…** if you need the file contents.

## Other fixture tools

| Task | Where |
|------|--------|
| Import a file from disk | **Add** → **Import From File** |
| Save all project fixtures to disk | **Save DB** (Fixtures header) |
| Load a saved database file | **Load DB** |
| Export one fixture to a file | Edit fixture → **Export Fixture** |

## Library on GitHub

**https://github.com/NicholasTracy/captivate-fixture-library**

See also [DMX setup](DMX-Setup) and [Saving projects](Saving-Projects).
