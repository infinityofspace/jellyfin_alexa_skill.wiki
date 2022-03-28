# Installation

Before you begin, make sure you meet the following requirements:

- up-to-date Jellyfin Server with public or local access
- free Amazon developer account
- python 3.7+ or docker and docker-compose installed
- optional:
    - free ngrok account to tunnel the server and skill if you're running a local access server

---

The initial setup requires several steps:

1. create a Alexa skill:
    1. go to the [Amazon Developer Console webpage](https://developer.amazon.com/alexa/console/ask) for Alexa and create
       a new skill
    2. now fill out the skill setup settings:
        1. the skill name can be custom, there are no requirements

            [[https://user-images.githubusercontent.com/30715462/160259416-a847c1f3-2b2c-4f70-bc2c-dbd0f7848dc9.png|width=400px]]

        2. choose one of the [supported languages of this skill](https://github.com/infinityofspace/jellyfin_alexa_skill#supported-languages) for the `Primary locale`

            [[https://user-images.githubusercontent.com/30715462/160259754-8085cd85-3cc8-4a34-875d-403dace553b6.png|width=400px]]

        3. choose `Custom` for the model type

            [[https://user-images.githubusercontent.com/30715462/160259780-0a71c613-e396-45cb-a3fc-f64f4d873436.png|width=800px]]

        4. choose `Provision your own` for the skill's backend resources

            [[https://user-images.githubusercontent.com/30715462/160259839-b5131219-f56c-4445-a539-a2cdb09273a0.png|width=600px]]

        5. on the next page choose `Start from Scratch` as 

            [[https://user-images.githubusercontent.com/30715462/160259786-b5dca35c-32db-4125-ad35-380c6ecd6726.png|width=800px]]

2. generate SMAPI tokens:
    1. create a new security profile for the SMAPI access
       described [here](https://developer.amazon.com/en-US/docs/alexa/smapi/get-access-token-smapi.html#configure-lwa-security-profile)
       to get a `CLIENT-ID` and `CLIENT-SECRET`
    2. install npm if you have not already installed it and install the ask-cli package: `npm install ask-cli -g`
    4. now setup the ask cli: `ask configure`
    5. use the client id and client secret from step i. to generate the refresh
       token: `ask util generate-lwa-tokens --client-id <CLIENT-ID> --client-confirmation <CLIENT-SECRET>`

_Note: The Skill id is needed for the interaction with the Alexa Skill. The SMAPI access is needed for the automatic
setup of the skill._

Use this [config file](skill.conf) and adjust the values which are commented as `required` in the config file. Save the
file in a safe place, because the file contains sensitive credentials. Also remember the save path, because the config
file will be used again later.

Now you are ready to perform the actual installation and startup, you have two options to use the project:

1. use docker:
    - use the prebuild images on [Github container registry](ghcr.io/infinityofspace/jellyfin_alexa_skill) and start the skill:
      ```commandline
      docker run \
      -v /path/to/the/skill.conf:/var/lib/jellyfin_alexa_skill/config/skill.conf \
      -v /path/to/persistence/skill/data:/var/lib/jellyfin_alexa_skill/data \
      ghcr.io/infinityofspace/jellyfin_alexa_skill:latest
      ```
   - or you can build the image locally by cloning this repo and checkout a desired release version for example `0.3.1` (you can find all releases [here](https://github.com/infinityofspace/jellyfin_alexa_skill/releases)):
      ```commandline
      git clone https://github.com/infinityofspace/jellyfin_alexa_skill
      cd jellyfin_alexa_skill
      git checkout 0.3.1
      docker build -t jellyfin_alexa_skill:latest .
      ```
      Now start the skill:
      ```commandline
      docker run \
      -v /path/to/the/skill.conf:/var/lib/jellyfin_alexa_skill/config/skill.conf \
      -v /path/to/persistence/skill/data:/var/lib/jellyfin_alexa_skill/data \
      jellyfin_alexa_skill:latest
      ```

OR

2. with pip:
    - install:
        - from pypi:
          ```commandline
          pip3 install jellyfin_alexa_skill
          ```
        - you can also install from source, clone the repo and checkout a desired release version for example `0.3.1` (you can find all releases [here](https://github.com/infinityofspace/jellyfin_alexa_skill/releases)):
          ```commandline
          git clone https://github.com/infinityofspace/jellyfin_alexa_skill
          cd jellyfin_alexa_skill
          git checkout 0.3.1
          python3 setup.py install
          ```
    - start the skill: `jellyfin_alexa_skill --config /path/to/skill.conf --data /path/to/skill/data/`

_Note: The default path for the skill.conf file is `/home/user/.jellyfin_alexa_skill/config/skill.conf` and for the
skill data path it is `/home/user/.jellyfin_alexa_skill/data`. You can adjust the paths with the `config` and `data` or
as environment variables `JELLYFIN_ALEXA_SKILL_CONFIG` and `JELLYFIN_ALEXA_SKILL_DATA`. Make sure the `skill.conf` is
writeable._

Now activate the skill in your Alexa app and link your Jellyfin account. Now you can use the skill with your Alexa
enabled devices.
Since this skill is in development mode, only Alexa devices associated with the account that created the skill can use it. Thus, your skill is "private" and cannot be used by other people.