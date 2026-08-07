# Perl-SDL3

> Perl bindings for [SDL 3](https://www.libsdl.org/) - Simple DirectMedia Layer - the cross-platform development library that provides low level access to audio, keyboard, mouse, joystick, and graphics hardware.

[![CPAN version](https://img.shields.io/cpan/v/SDL3)](https://metacpan.org/dist/SDL3)
[![License: Artistic 2.0](https://img.shields.io/badge/license-Artistic%202.0-blue)](https://opensource.org/licenses/Artistic-2.0)

The Perl-SDL3 organization maintains a modern, pure-Perl FFI wrapper around SDL 3 built on [Affix](https://metacpan.org/pod/Affix), plus the `Alien::` distributions that build and install SDL and its satellite libraries for you.

## Built with SDL3.pm

A few of the demos in the [`eg/` directory of SDL3.pm](https://github.com/Perl-SDL3/SDL3.pm), captured live:

**[Synopsis](https://github.com/Perl-SDL3/SDL3.pm/blob/main/basics/synopsis.pl)** - the module's synopsis: a bouncing box driven by SDL3's callback-based `:main` app framework, in `basics/synopsis.pl`.

![Bouncing box synopsis](https://raw.githubusercontent.com/Perl-SDL3/.github/refs/heads/main/screenshots/synopsis.gif)

**[Tetris](https://github.com/Perl-SDL3/SDL3.pm/blob/main/games/tetris.pl)** - a complete tetromino game with next-piece preview, landing shadow, and scoring, in `games/tetris.pl`.

![Tetris gameplay](https://raw.githubusercontent.com/Perl-SDL3/.github/refs/heads/main/screenshots/tetris.gif)

**[Particle waterfall](https://github.com/Perl-SDL3/SDL3.pm/blob/main/basics/particle_waterfall.pl)** - 1,000 particles that flow between five overlapping windows, hopping from one to the next based on SDL3 window z-order, in `basics/particle_waterfall.pl`.

![Particle waterfall](https://raw.githubusercontent.com/Perl-SDL3/.github/refs/heads/main/screenshots/particle_waterfall.gif)

## Repositories

| Repository | Description |
|---|---|
| [SDL3.pm](https://github.com/Perl-SDL3/SDL3.pm) | The wrapper itself bound through Affix ([CPAN](https://metacpan.org/dist/SDL3)). |
| [Alien-SDL3.pm](https://github.com/Perl-SDL3/Alien-SDL3.pm) | Builds and installs SDL3. |
| [Alien-SDL3_image.pm](https://github.com/Perl-SDL3/Alien-SDL3_image.pm) | Builds and installs SDL3_image. |
| [Alien-SDL3_mixer.pm](https://github.com/Perl-SDL3/Alien-SDL3_mixer.pm) | Builds and installs SDL3_mixer. |
| [Alien-SDL3_ttf.pm](https://github.com/Perl-SDL3/Alien-SDL3_ttf.pm) | Builds and installs SDL3_ttf. |
| [Alien-SDL3_net.pm](https://github.com/Perl-SDL3/Alien-SDL3_net.pm) | Builds and installs SDL3_net. |
| [Alien-SDL3_rtf.pm](https://github.com/Perl-SDL3/Alien-SDL3_rtf.pm) | Builds and installs SDL3_rtf. |


## Getting started

Install from CPAN:

```sh
cpanm SDL3
```

[Alien::SDL3](https://metacpan.org/pod/Alien::SDL3) is pulled in as a dependency and handles obtaining the SDL3 native library. Then:

```perl
use v5.40;
use SDL3 qw[:all :main];
my ( $x, $y, $dx, $dy, $ren ) = ( 300, 200, 5, 5 );

sub SDL_AppInit( $app, $ac, $av ) {
    state $win;
    SDL_Init(SDL_INIT_VIDEO);
    SDL_CreateWindowAndRenderer( 'Bouncing Box', 640, 480, 0, \$win, \$ren );
    SDL_SetRenderVSync( $ren, 1 );
    SDL_APP_CONTINUE;
}

sub SDL_AppEvent( $app, $ev ) {
    $ev->{type} == SDL_EVENT_QUIT ? SDL_APP_SUCCESS : SDL_APP_CONTINUE;
}

sub SDL_AppIterate($app) {
    $dx *= -1 if $x <= 0 || $x >= 620;
    $dy *= -1 if $y <= 0 || $y >= 460;
    $x  += $dx;
    $y  += $dy;
    SDL_SetRenderDrawColor( $ren, 20, 20, 30, 255 );
    SDL_RenderClear($ren);
    SDL_SetRenderDrawColor( $ren, int($x) % 255, int($y) % 255, 200, 255 );
    SDL_RenderFillRect( $ren, { x => $x, y => $y, w => 20, h => 20 } );
    SDL_RenderPresent($ren);
    SDL_APP_CONTINUE;
}
sub SDL_AppQuit { }
```

## Documentation

- [SDL3 on CPAN](https://metacpan.org/dist/SDL3)
- [SDL3 Wiki](https://wiki.libsdl.org/SDL3/FrontPage) - reference for the underlying API
- [Affix](https://metacpan.org/pod/Affix) - the FFI library that powers the wrapper

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report bugs, set up a development environment, and submit changes. Questions and feedback are welcome.

## License

Code in this organization is licensed under the [Artistic License 2.0](LICENSE). Documentation and other content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Individual repositories may carry their own licenses; see each repository's `LICENSE` file.
