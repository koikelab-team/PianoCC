# PianoCC: A Multimodal Dataset for Piano Coaching from Seat Pressure

<div align="center">

[![Project page](https://img.shields.io/badge/Project-page-87CEEB)](https://koikelab-team.github.io/PianoCC/)
[![Paper](https://img.shields.io/badge/Paper-WACV%2727-FFFFB4)](https://openaccess.thecvf.com/content/WACV2027/papers/Hirano_PianoCC_A_Multimodal_Dataset_for_Piano_Coaching_from_Seat_Pressure_WACV_2027_paper.pdf)

</div>

![PianoCC synchronizes video, pose, audio, keystrokes, and seat pressure with expert ratings and coaching.](pages/assets/images/teaser.png)

PianoCC captures how pianists support and shift their weight as they play. It pairs seat pressure with six-view video, 2D and 3D pose, audio, and MIDI across 7,009 sessions from 105 pianists performing 40 tasks. For a shared staccato chord task, three piano teachers rated seven aspects of technique and provided coaching comments.

PianoCC-LM answers questions about the task, pressure and posture, skill, and possible improvements. Combining pressure and pose yielded the closest agreement with expert coaching.

## Reference

```bibtex
@InProceedings{Hirano_2027_WACV,
    author    = {Hirano, Toshihiro and Nakabayashi, Ryo and Shioki, Momoko and Shiotani, Sachiko and Liao, Chen-Chieh and Peng, Yichen and Miyafuji, Shio and Koike, Hideki and Wu, Erwin and Furuya, Shinichi},
    title     = {PianoCC: A Multimodal Dataset for Piano Coaching from Seat Pressure},
    booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
    month     = {January},
    year      = {2027},
    pages     = {9244-9254}
}
```
