[This Google Drive Folder](https://drive.google.com/drive/folders/1z4yYF-LBxMoT3vXgtmsm3H06K-VtW5nF?usp=drive_link) contains our images and workflow (JSON) files. The images are sorted into folders by batch. Each batch folder also contains the workflow which was used to generate that batch. The workflows contain all inputs to the model for any given batch of images, including the positive and negative prompts and all settings.


The JSON workflows look like this:

{
  "last_node_id": 9,
  "last_link_id": 9,
  "nodes": [
    {
      "id": 4,
      "type": "CheckpointLoaderSimple",
      "pos": {
        "0": 26,
        "1": 474
      },
      "size": {
        "0": 315,
        "1": 98
      },
      "flags": {},
      "order": 0,
      "mode": 0,
      "inputs": [],
      "outputs": [
        {
          "name": "MODEL",
          "type": "MODEL",
          "links": [
            1
          ],
          "slot_index": 0
        },
        {
          "name": "CLIP",
          "type": "CLIP",
          "links": [
            3,
            5
          ],
          "slot_index": 1
        },
        {
          "name": "VAE",
          "type": "VAE",
          "links": [
            8
          ],
          "slot_index": 2
        }
      ],
      "properties": {
        "Node name for S&R": "CheckpointLoaderSimple"
      },
      "widgets_values": [
        "sd3_medium_incl_clips_t5xxlfp16.safetensors"
      ]
    },
    {
      "id": 8,
      "type": "VAEDecode",
      "pos": {
        "0": 1209,
        "1": 188
      },
      "size": {
        "0": 210,
        "1": 46
      },
      "flags": {},
      "order": 5,
      "mode": 0,
      "inputs": [
        {
          "name": "samples",
          "type": "LATENT",
          "link": 7
        },
        {
          "name": "vae",
          "type": "VAE",
          "link": 8
        }
      ],
      "outputs": [
        {
          "name": "IMAGE",
          "type": "IMAGE",
          "links": [
            9
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "VAEDecode"
      }
    },
    {
      "id": 6,
      "type": "CLIPTextEncode",
      "pos": {
        "0": 415,
        "1": 186
      },
      "size": {
        "0": 422.84503173828125,
        "1": 164.31304931640625
      },
      "flags": {},
      "order": 2,
      "mode": 0,
      "inputs": [
        {
          "name": "clip",
          "type": "CLIP",
          "link": 3
        }
      ],
      "outputs": [
        {
          "name": "CONDITIONING",
          "type": "CONDITIONING",
          "links": [
            4
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "CLIPTextEncode"
      },
      "widgets_values": [
        "\"A high-resolution ground-based optical surveillance scene set in the forests or expansive plains of Eastern Europe during daylight, captured from a turret-mounted camera positioned at ground level. The environment reflects the war-torn landscapes of Ukraine, featuring dense tree lines or open grassy areas with subtle signs of conflict such as distant military equipment or camouflage netting. In the sky above, an improvised or DIY quadcopter-type UAV is actively flying during the terminal stage of its attack run. The drone is a true quadcopter with exactly four arms and four rotors, appearing rugged with exposed wires similar to a DJI Flamewheel or FPV racing quadcopter. It is flying at an altitude between 3 to 10 meters above the ground, approaching the target area at a low altitude, partially obscured by vegetation or terrain features, with slight motion blur indicating rapid movement. Surrounding elements include undisturbed vegetation, natural terrain variations, and remnants of infrastructure like barbed wire or watchtowers, providing context without overcrowding the scene. The image features realistic lighting and shadows consistent with the time of day, ensuring the UAV is clearly visible against the backdrop of Eastern European wilderness or open plains from the ground-level perspective.\"\n"
      ]
    },
    {
      "id": 7,
      "type": "CLIPTextEncode",
      "pos": {
        "0": 435,
        "1": 397
      },
      "size": {
        "0": 425.27801513671875,
        "1": 180.6060791015625
      },
      "flags": {},
      "order": 3,
      "mode": 0,
      "inputs": [
        {
          "name": "clip",
          "type": "CLIP",
          "link": 5
        }
      ],
      "outputs": [
        {
          "name": "CONDITIONING",
          "type": "CONDITIONING",
          "links": [
            6
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "CLIPTextEncode"
      },
      "widgets_values": [
        "\"A high-resolution ground-based optical surveillance scene set in the forests or expansive plains of Eastern Europe during daylight, captured from a turret-mounted camera positioned at ground level. The environment mirrors the war-torn landscapes of Ukraine, featuring dense tree lines or open grassy areas with subtle signs of conflict such as distant military equipment or camouflage netting. The turret's line of sight extends forward across the terrain, showcasing undisturbed vegetation, natural terrain variations, and remnants of infrastructure like barbed wire or watchtowers, providing a realistic operational context. No aerial objects such as drones, birds, or aircraft are present in the sky or surrounding areas. The environment appears calm with no signs of aerial activity. Realistic lighting and shadows consistent with the time of day enhance the authenticity of the surveillance image from the ground-level perspective.\"\n"
      ]
    },
    {
      "id": 3,
      "type": "KSampler",
      "pos": {
        "0": 971,
        "1": 414
      },
      "size": {
        "0": 315,
        "1": 262
      },
      "flags": {},
      "order": 4,
      "mode": 0,
      "inputs": [
        {
          "name": "model",
          "type": "MODEL",
          "link": 1
        },
        {
          "name": "positive",
          "type": "CONDITIONING",
          "link": 4
        },
        {
          "name": "negative",
          "type": "CONDITIONING",
          "link": 6
        },
        {
          "name": "latent_image",
          "type": "LATENT",
          "link": 2
        }
      ],
      "outputs": [
        {
          "name": "LATENT",
          "type": "LATENT",
          "links": [
            7
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "KSampler"
      },
      "widgets_values": [
        881398154040223,
        "randomize",
        75,
        12.46,
        "euler",
        "normal",
        1
      ]
    },
    {
      "id": 5,
      "type": "EmptyLatentImage",
      "pos": {
        "0": 473,
        "1": 609
      },
      "size": {
        "0": 315,
        "1": 106
      },
      "flags": {},
      "order": 1,
      "mode": 0,
      "inputs": [],
      "outputs": [
        {
          "name": "LATENT",
          "type": "LATENT",
          "links": [
            2
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "EmptyLatentImage"
      },
      "widgets_values": [
        224,
        224,
        100
      ]
    },
    {
      "id": 9,
      "type": "SaveImage",
      "pos": {
        "0": 1519,
        "1": -142
      },
      "size": {
        "0": 484.4239196777344,
        "1": 427.50335693359375
      },
      "flags": {},
      "order": 6,
      "mode": 0,
      "inputs": [
        {
          "name": "images",
          "type": "IMAGE",
          "link": 9
        }
      ],
      "outputs": [],
      "properties": {},
      "widgets_values": [
        "batch15"
      ]
    }
  ],
  "links": [
    [
      1,
      4,
      0,
      3,
      0,
      "MODEL"
    ],
    [
      2,
      5,
      0,
      3,
      3,
      "LATENT"
    ],
    [
      3,
      4,
      1,
      6,
      0,
      "CLIP"
    ],
    [
      4,
      6,
      0,
      3,
      1,
      "CONDITIONING"
    ],
    [
      5,
      4,
      1,
      7,
      0,
      "CLIP"
    ],
    [
      6,
      7,
      0,
      3,
      2,
      "CONDITIONING"
    ],
    [
      7,
      3,
      0,
      8,
      0,
      "LATENT"
    ],
    [
      8,
      4,
      2,
      8,
      1,
      "VAE"
    ],
    [
      9,
      8,
      0,
      9,
      0,
      "IMAGE"
    ]
  ],
  "groups": [],
  "config": {},
  "extra": {
    "ds": {
      "scale": 0.5131581182307067,
      "offset": [
        -659.408090314692,
        572.4738204882228
      ]
    }
  },
  "version": 0.4
}
